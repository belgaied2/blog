---
title: "Installing Harvester on Latitude.sh with Terraform and iPXE"
description: "How to install Harvester v1.9 on Latitude.sh bare metal with Terraform and iPXE, including the three network configurations I tested and the one to use."
summary: "How to install Harvester v1.9 on Latitude.sh bare metal with Terraform and iPXE, including the three network configurations I tested and the one to use."
date: 2026-11-26T10:00:00+01:00
tags:
  - Harvester
  - Latitude.sh
  - Terraform
  - Bare metal
  - Virtualization
keywords:
  - Harvester
  - Latitude.sh
  - Terraform
  - iPXE
  - bare metal
  - Harvester install
---

> A Terraform module that deploys bare metal servers on Latitude.sh and installs Harvester unattended over iPXE. It particularly covers the UEFI requirement and the networking approach.

## Why would you run Harvester on Latitude.sh

Renting Bare Metal servers on the cloud can be a very viable solution for playing with [Harvester HCI](https://harvesterhci.io/). It is useful for rapidly deploying and then destroying test environments and POCs, or for adding some elasticity to your on-premises deployment. For example, while many enterprises would love to run AI workloads on virtualized infrastructure, getting GPUs for on-premises data centers rarely makes sense in the current market.

These are some of the reasons why I was drawn toward Equinix Metal a while back. You will certainly agree that deploying in the cloud, especially for elasticity or ephemeral environments, should be automated. That was one of the strengths of Equinix Metal, and Harvester's developer team did a good job at automating the procedure using iPXE on Equinix Metal. Unfortunately, the Equinix Metal service itself [was sunset this year](https://equinixcc.us.newsweaver.com/1rpgd458xq/zdvgsdsr1v8).

That sent me searching for alternatives, and one particularly promising Bare Metal provider ended up being [Latitude.sh](https://www.latitude.sh/). The service appealed to me for many reasons:

- Hourly billing
- The same API-first approach to deploying Bare Metal servers
- A large choice of NVIDIA GPUs, especially prosumer-grade ones that have acceptable prices.
- Access to IPMI through a secure VPN
- Programmatic network configuration (great for Harvester's bridged networking)
- An available Terraform provider
- A very responsive and willing team, who shipped a ton of improvements over the past year.

So, I went ahead and tried deploying Harvester on Latitude.sh, first manually, which was simple enough, and then automatically, which was more challenging. That is where I think this blog post can help you.

## The 10,000 feet view

- Three Harvester nodes on Latitude.sh
- Cost: $3.36/hour for all 3
- Takes about 40 minutes from `terraform apply` to a working Harvester Dashboard.

This post will focus on the technical implementation: the choices, the scripts, the pain points. If you are more interested in the comparison to Equinix Metal, check out the [Latitude.sh after Equinix Metal](/blog/harvester/latitude-vs-metal/) post, which covers whether it is a good replacement.

## Let's get to the nitty-gritty details

These are the results of the implementation described in this post:

| Nodes        | 3 × `f4.metal.small`, 12 cores, 96 GiB, 2 × 960 GB NVMe |
| ------------ | ------------------------------------------------------- |
| Harvester    | v1.9.1, RKE2 v1.36.6+rke2r1                             |
| etcd         | 3 members, all control-plane                            |
| Longhorn     | schedulable on all three                                |
| VIP failover | about 35 seconds after powering off the holder          |
| Cost         | $3.27/h for the nodes, $0.02/h for a router VM          |

A single node is cheaper and simpler, on `m4.metal.small` at $0.81/h, and it should be your first choice for testing purposes. This approach, however, tests the full HA cluster setup, which I wanted to prove.

### How the install works

Since no Bare Metal cloud service will offer you complete control over DHCP, there will be no TFTP server and no DHCP customisation. However, Latitude.sh offers you the option to use custom iPXE scripts when creating a node. So, my choice was to generate iPXE scripts dynamically using Terraform.

The script carries the kernel, initrd and root filesystem URLs plus every installer argument, so the server needs nothing from your network except HTTPS to `releases.rancher.com`.

### Picking a Bare Metal server type, and checking stock for the location

Harvester documents 8 vCPU and 32 GiB for testing, 16 and 64 for production. `f4.metal.small` will do just fine in both situations with its 12 cores and 96 GiB.

**Small Gotcha**: when choosing your plan, beware that Latitude.sh pricing defaults to **hourly prices with monthly billing**. Hourly billing can be nearly twice as expensive.

This is a simple script to check the stock and hourly pricing for each plan (server type):

```sh
TOKEN=<YOUR_LATITUDE_TOKEN>
curl -s -H "Authorization: Bearer $TOKEN" https://api.latitude.sh/plans |
  jq -r '.data[] | .attributes as $a | $a.regions[] |
    select(.locations.in_stock | index("AMS")) |
    "\($a.name)\t\(.locations.in_stock_count.AMS) in stock\t$\(.pricing.USD.hour)/h"'
```

### A pre-requisite: find out the NIC (network card) name(s)

The installer needs the Linux name of the management interface. However, Latitude.sh doesn't expose those in the API. You might think that would defeat automation, but not really. On these machines it turned out to be `enp1s0f1`, with the private port at `enp1s0f0`, and it tends to be stable across runs and between servers of the same **plan**. So, it is worth verifying once before running the automation.

The script handles that verification for you:

1. Leave `management_interface_name` empty, and it renders the script with `harvester.install.automatic=false`.
2. The installer comes up in its text UI, and you read the name.
3. Set the name and apply again.

```sh
ip -br link
```

**Note: The installer UI and logs run on `tty1`, not on the serial console**, even with `harvester.install.tty=ttyS0`. The out-of-band SOL session printed its banner and nothing else, while the installer was busy on the graphical console in the Latitude dashboard. Use Remote Access there for the discovery boot, not the serial console.

### Timing the automatic installation

Timings from the single-node reference run on 2026-11-23, `m4.metal.small`, Amsterdam:

| Step | Delta |
|---|---|
| Apply starts, server created | 0 |
| Apply returns after the reinstall | 7m42s |
| RKE2 node reports Ready | 10m48s |
| `https://<node-ip>` answers | 11m36s |

The three-node VLAN run on 2026-11-24:

| Step | Delta |
|---|---|
| Apply to VIP answering | ~14 minutes |
| Joins Ready, three nodes in cluster | ~20 minutes after the first |

Those numbers depend on Latitude provisioning, which is the least predictable part of the whole exercise; see the failures below.

## Networking: three network configurations tested

When you deploy Harvester, each node has an IP, and the cluster should expose a VIP that serves the Dashboard and the API. How the nodes and the VIP are accessible to you and to the world can have an impact on security, usefulness and performance.

Since I was not looking for production use, I tested three configurations. But not all of them might make sense in a production deployment:

1. All three servers have public IPs that are automatically assigned by Latitude.sh.
2. All three servers are on a public network, and get public IPs in the same subnet.
3. A private VLAN with a router VM (the best solution for production).

### Public networking, one `/31` per server

By default each server gets a public `/31`: its own address and the gateway. Three nodes sit on three separate Layer 2 segments, and a Harvester VIP floats by ARP inside one subnet. The problem is: since the public subnet is full (node + gateway), the VIP cannot attach anywhere. So, it needs to be on another network, attached to the secondary NIC of the node.

The project's Elastic IP looks like the answer. It is a BGP address in a different `/24`, and Latitude refuses to move it between servers:

```
422 BGP_ELASTIC_IP_NOT_UPDATABLE
```

Latitude expects the server to announce that address over BGP. Harvester does not speak BGP for its VIP. The conclusion is that this configuration doesn't seem to work great on a multi-node Harvester cluster. The VIP's attachment is awkward, and needs the use of the secondary NIC, which would need to expose a public IP. Additionally, BGP doesn't play nice with a floating IP for a cluster.

I would only recommend this setup for a quick-and-dirty MVP of Harvester with a single node.

### A public network with a routed block

A `latitudesh_public_network` is a routed `/29` or `/28` shared by servers bonded onto it. It gives all nodes one segment, so the VIP can float. It is a preview feature, available only where the region advertises `public_network`: ASH, CHI, LAX2, LON2, MIA2, SYD2, TOR, TYO3, TYO4. Amsterdam has private VLANs but not public networks.

I got a single node working this way, and the three-node deployment failed. This is what I learned from this attempt:

- Latitude bonds both NICs with **802.3ad LACP**, not the installer's default `active-backup`, so the bond options have to be passed explicitly. Actually, this setting is better for production Harvester environments. The default is only that way for compatibility.
- The kernel command line is **limited to 2048 bytes**. Two SSH keys pushed mine to 2135 characters and silently dropped the trailing `harvester.os.dns_nameservers`, after which a static configuration failed with `Invalid configuration: DNS servers are required for static IP address`. This is particularly important if your kernel command line options for the installer become complex. You **must** then offload the options to a config file.
- We have a race condition for DHCP on the installer's default-route check. One attempt logged `No default route found` about a minute after boot, before the bond's lease arrived.
- The join nodes never finished provisioning. They sat in `deploying` for over thirty minutes with no ports answering, on two separate attempts. Node 1 always provisioned in 5 to 14 minutes.
- A `/28` cannot be released once created: `422 PUBLIC_NETWORK_NOT_RELEASABLE`, "configured on the switches", which needs a support ticket. Additionally, a `/28` public network costs $64/month on top of the servers, which is not optimal for sandbox environments.

### A private VLAN with a router VM: simple, works

Latitude.sh offers the option, for free, to define a private network (VLAN) and attach it to nodes, both Bare Metal and VMs. That makes it possible to easily set up a Bare Metal cluster with multiple Harvester nodes inside that VLAN, and a router VM that provides access to those nodes and the VIP.

To keep the setup as simple as possible, the VM is only configured to use Tailscale as a subnet router. This has the following advantages:

- No configuration of `iptables` or other complex routing tools
- No direct internet exposure is needed once the router VM joins the tailnet: better security posture
- The setup works for sandbox testing environments as well as most potential production settings.
- Tailscale can act as a VPC peering solution, letting the Harvester cluster join your LAN.

This is the design in the repo now, verified end to end in Dallas on 2026-11-24.

```
private VLAN 2123, 10.10.0.0/24
  harvester-router   vm-micro, public port + 10.10.0.2
                     Tailscale subnet router for 10.10.0.0/24
                     nft masquerade to its public address
  harv-1..3          f4.metal.small, standard public /31 for the live installer
                     management on enp1s0f0, VLAN 2123, 10.10.0.11-13
                     default route via 10.10.0.2
  VIP                10.10.0.100
```

The VLAN gives every node one Layer 2 segment, so the VIP floats by ARP. The router does two jobs: it advertises the subnet into the tailnet, so you reach the cluster from anywhere, and it masquerades the VLAN to its public address, so the nodes have egress.

The installer arguments that matter:

```
harvester.install.management_interface.method=static
harvester.install.management_interface.ip=10.10.0.11
harvester.install.management_interface.subnet_mask=255.255.255.0
harvester.install.management_interface.gateway=10.10.0.2
harvester.install.management_interface.interfaces=name:enp1s0f0
harvester.install.management_interface.vlan_id=2123
harvester.install.vip=10.10.0.100
harvester.install.vip_mode=static
```

`enp1s0f0` is the private port; `enp1s0f1` carries the public address the live installer uses to fetch its artifacts. The installer builds `mgmt-br.2123` on top of the private port.

One timing detail that matters: **the VLAN tag has to exist on the switch port before the installer configures the interface**. Terraform creates the assignment right after the server, and the installer starts a few minutes later, so the module puts a `sleep 300` at the top of the iPXE script. Without it the install fails at the network step.

Cost:

- $0.02/h for the router
- $3.27/h for the nodes
- No `/28` fee

## The record, and what it costs

All four runs are in the repository, with timestamps, error strings and costs: `docs/RUN-2026-11-23.md`, `RUN-2026-11-24-HA.md`, `RUN-2026-11-24-VLAN.md`.

```sh
terraform destroy
```

Then confirm the project shows zero servers in the dashboard. A forgotten three-node cluster is $78 a day.

## Key Takeaways

If you need to remember a couple of items from this article, they should be the following:

- It is possible to deploy Harvester v1.9 onto Latitude.sh in a fully automated way using Terraform and iPXE, and still benefit from Harvester's full functionality, including bridged networking.
- The best approach would be nodes in a private network that is routed through a VM acting as a Tailscale subnet router.
- The code lives at https://github.com/belgaied2/harvester-latitudesh
- You can test it yourself for less than $1 (single node, lower tier server, less than 1 hour of lab).

If you have any suggestions, don't hesitate to create an issue or a pull request.
