---
title: "Latitude.sh after Equinix Metal: a Harvester verdict"
description: "Equinix Metal shut down in June 2026. After four Harvester installs on Latitude.sh, what the platform handles, what it does not, and who should care."
summary: "Equinix Metal shut down in June 2026. After four Harvester installs on Latitude.sh, what the platform handles, what it does not, and who should care."
date: 2026-11-26T10:30:00+01:00
cover: "/covers/latitude-vs-metal.webp"
tags:
  - Harvester
  - Latitude.sh
  - Equinix Metal
  - Bare metal
keywords:
  - Latitude.sh
  - Equinix Metal
  - Harvester
  - bare metal
  - HCI
---

> Equinix Metal shut down in June 2026. After four runs installing Harvester on Latitude.sh, here is what the platform handles, what it does not, and who should care.

Equinix Metal reached end of life on **30 June 2026**. Every server was deleted the next day, new resources stopped being creatable, and the console goes offline on 31 December 2026. For anyone who followed Harvester's bare-metal documentation, that removed the only Bare Metal cloud option ever documented.

After some research, I figured that Latitude.sh might be a great candidate to replace it, and I have now automated Harvester's installation on Latitude.sh in multiple configurations. See the [Harvester on Latitude.sh](/blog/harvester/harvester-on-latitudesh/) post for the technical details. This post is about the verdict: **Is Latitude.sh a good replacement for Equinix Metal as a Bare Metal Cloud for Harvester?**

## What is Latitude.sh

Latitude.sh is a Bare Metal Cloud provider with multiple alluring features:

- Present in a variety of locations worldwide (26 regions), including European ones
- Hourly billing
- A Terraform provider
- An API and a CLI that cover most things: servers, networks, SSH keys, Floating IPs, and more
- Native iPXE support
- VLANs (very useful for Harvester's bridged networking)
- Out-of-band consoles
- Public networks
- A user-friendly UI

This makes it a good basis for Harvester deployments.

## What worked in my tests

A three-node HA cluster in Dallas, on a private VLAN, with a Tailscale router VM providing access and egress (which can be the basis for a VPC peering solution):

|           |                                                         |
| --------- | ------------------------------------------------------- |
| Harvester | v1.9.1, RKE2 v1.36.6                                    |
| Nodes     | 3 × `f4.metal.small`, 12 cores, 96 GiB, 2 × 960 GB NVMe |
| Cluster   | etcd 3, Longhorn on all nodes, VIP answering            |
| Failover  | about 35 seconds after powering off the VIP holder      |
| Cost      | $3.36/h including the router                            |

Install automation is the part I would miss most if I moved. The whole cluster comes from one `terraform apply`: servers launched, iPXE scripts rendered, installs run and cluster deployed.

## What did not work

**Default public networking cannot carry a VIP.** Each server gets a public `/31`, which puts three nodes on three separate Layer 2 segments. A VIP that floats by ARP has nowhere to float. The project's Elastic IP is a BGP address in another `/24`, and moving it between servers returns `422 BGP_ELASTIC_IP_NOT_UPDATABLE`. Latitude expects BGP announcement; Harvester could do BGP through KubeVIP, but it is complex to set up and the final result is not desirable in my opinion anyway. This setup is mostly useful for short MVP tests on a single node.

**Provisioning is the least predictable part.** Node 1 always came up in 5 to 14 minutes but joins are more sporadic, and need to be timed correctly. Do not expect nodes to deploy Harvester in parallel. However, this is not a Latitude.sh problem; it is the design of Harvester/RKE2 deployments.

**Some facts are not in the API.** The management NIC name is not exposed. You find it by booting the installer in interactive mode and reading `ip -br link`. Nor is the disk device, which is `/dev/nvme0n1` on NVMe-only plans and `/dev/sda` elsewhere. It is possible to work around this using automation, but it would be a nice addition to have these exposed through the API (Latitude.sh? If you are reading this, be my guest.)

## Comparing to Equinix Metal, honestly

Metal's pricing and API are no longer obtainable, so I cannot run a live comparison, and repeating old price tables would be inventing evidence. The useful comparison is capability:

| Capability                   | Equinix Metal                  | Latitude.sh                               |
| ---------------------------- | ------------------------------ | ----------------------------------------- |
| Hourly bare metal            | discontinued                   | yes, 26 regions                           |
| Custom iPXE / UEFI           | yes                            | yes, confirmed on two plans               |
| Private VLAN between nodes   | yes                            | yes                                       |
| Public block shared by nodes | yes                            | preview, 9 regions, paid, hard to release |
| Portable public VIP          | via BGP, `metallb` and friends | via BGP, not tested.                      |
| Terraform provider           | archived with the product      | maintained, v4.8.0                        |
| Out-of-band console          | yes                            | yes, SOL plus dashboard KVM               |

## The verdict

If you want to evaluate Harvester, or run a lab cluster in the cloud for a few hours, Latitude.sh works and costs about $13 for a four-hour three-node run. The private VLAN design is documented and reproducible.

If you need a production cluster, this is also possible. You will need to do more integration work, such as a router VM, and potentially use it for VPC peering. Latitude.sh offers all the necessary tools for a good Harvester experience: full automation and private subnets with VLAN support. You could attach multiple VLANs to make Harvester VLAN aware.

A networking solution such as Tailscale is also very useful here: it greatly simplifies the setup for a sandbox environment, but also helps set the building blocks for a full VPC peering solution that is secure and auditable.

The install tutorial, with timings, kernel arguments and the four run logs, is in [Installing Harvester on Latitude.sh with Terraform and iPXE](/blog/harvester/harvester-on-latitudesh/). The module is [harvester-latitudesh](https://github.com/belgaied2/harvester-latitudesh).

Do you have improvement suggestions or other cloud candidates for Harvester? Create an issue on GitHub!
