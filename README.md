<p align="center">
  <img src="assets/banner.svg" alt="Awesome Dedicated Cloud Networking — Curated List of Cloud Interconnects, Private BGP Peering, SD-WAN & Open-Source Mesh Backbones" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Cloud-Networking/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Dedicated-Cloud-Networking?style=for-the-badge&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Dedicated Cloud Networking

> **The definitive curated directory of Dedicated Cloud Interconnects, Network-as-a-Service (NaaS), Private BGP Peering, Software-Defined WAN (SD-WAN), Encrypted WireGuard/IPsec Mesh Backbones, and High-Speed eBPF/DPDK Packet Routing.**

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dedicated Cloud Networking** and **Multi-Cloud Connectivity**. These tools establish low-latency, high-bandwidth, private network interconnects between on-premises datacenters, colocation facilities, and multi-cloud VPCs—bypassing the public internet via dedicated fiber circuits, BGP routing daemons, WireGuard/IPsec encrypted overlays, eBPF/DPDK software routers, and Software-Defined WAN (SD-WAN) fabrics.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)

---

## 🌐 Sector Overview & Market Dynamics

The global **Dedicated Cloud Networking, Cloud Interconnect, and SD-WAN/SASE** market is estimated at **$25B–$35B+ annually**, driven by enterprise multi-cloud adoption, AI/ML data-center traffic, and strict latency/compliance requirements. The sector is **concentrated (oligopolistic) at the hyperscaler on-ramp layer**—dominated by AWS Direct Connect, Azure ExpressRoute, Google Cloud Interconnect, and OCI FastConnect—while remaining **moderately fragmented across Network-as-a-Service (NaaS) fabrics and managed SD-WAN/SASE**, where specialized providers (Equinix, Megaport, Cloudflare, Cato Networks, Aryaka, PacketFabric) compete on global PoP density, API automation, and converged security.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Direct Connect](https://amazon.com)** | Cloud service establishing dedicated private fiber connections from on-premises networks or colocation cages directly into AWS VPCs and Transit Gateways with consistent network performance. | $0.30/hr (~$219/mo) for 1 Gbps dedicated port; $2.25/hr for 10 Gbps | No free tier; hourly port billing starts immediately upon provisioning (inbound data transfer is $0/GB). | Amazon: ~$638B+ annual revenue |
| **[Google Cloud Interconnect (Dedicated & Partner)](https://google.com)** | Enterprise-grade private connectivity linking external networks directly to Google's global edge network via Dedicated Interconnect (10G/100G circuits) or Partner Interconnect. | $2.328/hr (~$1,700/mo) for 10 Gbps circuit + $0.10/hr per VLAN attachment | No Always Free tier; new GCP accounts get $300 in free trial credits valid for 90 days (inbound data is $0/GB). | Alphabet (Google): ~$350B+ annual revenue |
| **[Microsoft Azure ExpressRoute](https://microsoft.com)** | Private connectivity service extending on-premises networks into the Microsoft Cloud over private connections facilitated by connectivity providers with built-in Layer 3 BGP redundancy. | $0/mo base port fee (Local SKU, metered egress); Standard SKU starts ~$50–$300/mo + Gateway (~$50+/mo) | No permanent free tier; Azure Free Account offers $200 credit for 30 days (excludes production ExpressRoute circuits). | Microsoft: ~$245B+ annual revenue |
| **[Oracle Cloud Infrastructure (OCI) FastConnect](https://oracle.com)** | Dedicated, private network connectivity service providing predictable low-latency, high-bandwidth connections (up to 400 Gbps) between on-premises datacenters and Oracle Cloud without traversing the public internet. | $0.2125/hr (~$155/mo) for 1 Gbps port; $1.275/hr (~$930/mo) for 10 Gbps port | Not included in OCI Always Free tier (requires Pay-As-You-Go or Annual Universal Credits; OCI Site-to-Site VPN is free). | Oracle: ~$53B+ annual revenue |
| **[Equinix Fabric](https://equinix.com)** | Software-defined interconnection service allowing enterprises to dynamically connect physical colocation infrastructure and network edge devices directly to cloud providers worldwide. | ~$100s–$1,000s/mo depending on IBX metro, port size (1G–100G, 12-mo min), and Virtual Connection bandwidth (50 Mbps+) | 60-day free trial for Fabric Cloud Router Standard (via AWS Marketplace) bundling two 200 Mbps virtual connections. | Equinix: ~$10.06B TTM revenue (2026) |
| **[Cloudflare Magic Transit & Magic WAN](https://cloudflare.com)** | Global Anycast network service delivering BGP-based IP transit, private WAN routing, and inline L3/L4 DDoS mitigation across corporate offices, datacenters, and cloud VPCs. | ~$5,000+/mo (annual enterprise contract; varies by traffic volume, sites, and Cloudflare One seats) | No free tier or self-serve trial; requires enterprise sales engagement for PoC evaluation. | Cloudflare: ~$2.73B TTM revenue (2026) |
| **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)** | Converged global SD-WAN and network security service connecting branch offices, mobile users, and cloud datacenters over a SLA-backed private global backbone. | Annual/multi-year enterprise subscription priced per-user, per-socket, and bandwidth tier | No self-serve free tier; structured Proof of Concept (PoC) trials available via sales/partners with evaluation user licenses & vSockets. | Cato Networks: $415M+ ARR (2026) / $4.8B valuation |
| **[Megaport](https://megaport.com)** | Network-as-a-Service (NaaS) platform enabling on-demand, software-defined private interconnections and virtual cloud routers (MCR) across AWS, Azure, Google Cloud, Oracle, and global datacenters. | ~$615/mo for entry-level data center to cloud connectivity ($100/mo per 10-IPsec tunnel pack) | No permanent free tier; 30-day no-cost trial available via AWS Marketplace for Megaport Cloud Router (MCR) & VXCs. | Megaport: ~$210M USD annual revenue (FY26) |
| **[Aryaka Unified SASE as a Service](https://aryaka.com)** | Managed global SD-WAN service built on a dedicated Layer 2/Layer 3 private core network with built-in WAN optimization and deterministic multi-cloud application performance. | Under $150/site/month for entry-level SME/lean site configurations | No self-serve free trial (requires ANAP/PoP provisioning); guided demos & custom PoCs available via sales. | Aryaka: ~$90M annual revenue (FY26) / $84M acquisition valuation |
| **[PacketFabric](https://packetfabric.com)** | Cloud-scale Network-as-a-Service (NaaS) backbone offering instant API-driven provisioning of point-to-point circuits, hybrid cloud connectivity, and multi-cloud routing. | ~$100/mo for hosted hybrid cloud connections; 1 Gbps Ethernet ports start at $325/mo (month-to-month) | No free trial for live circuits/ports; free portal account provides access to network map & pricing calculator. | PacketFabric: ~$17M–$35M est. annual revenue ($110M funding) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers) — Open-source, self-hosted implementation of the Tailscale control server enabling private WireGuard mesh networking and subnet routing across cloud providers.
- **[Tailscale](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers) — Zero-config WireGuard-based mesh VPN client and subnet router for secure, encrypted multi-cloud and on-premises connectivity.
- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers) — Open-source zero-trust networking and WireGuard mesh platform combining SSO authentication, automated peer discovery, and private cloud routing gateways.
- **[OpenWrt](https://github.com/openwrt/openwrt)** [![GitHub_Stars](https://img.shields.io/github/stars/openwrt/openwrt?style=social&color=white)](https://github.com/openwrt/openwrt/stargazers) — Highly extensible open-source Linux operating system for embedded and virtual routers supporting WireGuard, BGP/OSPF, SQM QoS, and SD-WAN overlays.
- **[Cilium (Cluster Mesh & BGP Control Plane)](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) — CNCF eBPF-based networking and security platform enabling native BGP peering with top-of-rack/cloud routers and encrypted multi-cluster/multi-cloud pod connectivity.
- **[Nebula (Defined Networking / Slack)](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers) — Scalable, open-source overlay networking tool originally created at Slack featuring mutual cryptographic identity certificates, NAT traversal, and direct peer-to-peer mesh routing.
- **[ZeroTier](https://github.com/zerotier/ZeroTierOne)** [![GitHub_Stars](https://img.shields.io/github/stars/zerotier/ZeroTierOne?style=social&color=white)](https://github.com/zerotier/ZeroTierOne/stargazers) — Software-defined global Ethernet switch and encrypted P2P/multi-cloud overlay network virtualizing Layer 2/Layer 3 connectivity across any infrastructure.
- **[SoftEther VPN](https://github.com/SoftEtherVPN/SoftEtherVPN)** [![GitHub_Stars](https://img.shields.io/github/stars/SoftEtherVPN/SoftEtherVPN?style=social&color=white)](https://github.com/SoftEtherVPN/SoftEtherVPN/stargazers) — Multi-protocol open-source VPN and virtual Layer 2/Layer 3 Ethernet bridging software for hybrid cloud interconnects.
- **[Netmaker](https://github.com/gravitl/netmaker)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white)](https://github.com/gravitl/netmaker/stargazers) — Cloud-native open-source virtual networking and mesh SD-WAN platform built on kernel WireGuard for automating fast, encrypted multi-cloud and datacenter-to-cloud networks.
- **[Flannel](https://github.com/flannel-io/flannel)** [![GitHub_Stars](https://img.shields.io/github/stars/flannel-io/flannel?style=social&color=white)](https://github.com/flannel-io/flannel/stargazers) — Lightweight Layer 3 network fabric for Kubernetes supporting VXLAN, WireGuard, and host-gw backends across hybrid cloud clusters.
- **[Project Calico](https://github.com/projectcalico/calico)** [![GitHub_Stars](https://img.shields.io/github/stars/projectcalico/calico?style=social&color=white)](https://github.com/projectcalico/calico/stargazers) — High-performance container and VM networking platform with native BGP peering, eBPF/IPtables data planes, and WireGuard encryption.
- **[OPNsense](https://github.com/opnsense/core)** [![GitHub_Stars](https://img.shields.io/github/stars/opnsense/core?style=social&color=white)](https://github.com/opnsense/core/stargazers) — Open-source FreeBSD-based firewall and routing platform supporting FRRouting (BGP/OSPF), WireGuard, IPsec, CARP high availability, and traffic shaping for cloud edge gateways.
- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers) — Open-source zero-trust programmable overlay network allowing applications and private cloud endpoints to connect securely over smart-routed edge routers without exposing inbound ports.
- **[DPDK (Data Plane Development Kit)](https://github.com/DPDK/dpdk)** [![GitHub_Stars](https://img.shields.io/github/stars/DPDK/dpdk?style=social&color=white)](https://github.com/DPDK/dpdk/stargazers) — Linux Foundation open-source set of libraries and network interface controller drivers enabling kernel-bypass packet processing for ultra-low-latency cloud gateways and NFV appliances.
- **[FRRouting (FRR)](https://github.com/FRRouting/frr)** [![GitHub_Stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) — Flagship open-source IP routing protocol suite for Linux and Unix platforms implementing BGP, OSPF, IS-IS, RIP, PIM, BFD, and EVPN—widely deployed as the routing engine for Direct Connect, FastConnect, and ExpressRoute gateways.
- **[GoBGP](https://github.com/osrg/gobgp)** [![GitHub_Stars](https://img.shields.io/github/stars/osrg/gobgp?style=social&color=white)](https://github.com/osrg/gobgp/stargazers) — Modern open-source BGP implementation written in Go featuring a clean gRPC/REST API for programmatic route injection, BGP Flowspec, and automated traffic engineering.
- **[Open vSwitch (OVS)](https://github.com/openvswitch/ovs)** [![GitHub_Stars](https://img.shields.io/github/stars/openvswitch/ovs?style=social&color=white)](https://github.com/openvswitch/ovs/stargazers) — Production-quality multilayer virtual switch supporting VXLAN, Geneve, GRE tunnels, and OpenFlow for software-defined cloud backbones.
- **[strongSwan](https://github.com/strongswan/strongswan)** [![GitHub_Stars](https://img.shields.io/github/stars/strongswan/strongswan?style=social&color=white)](https://github.com/strongswan/strongswan/stargazers) — Enterprise-grade open-source IKEv1/IKEv2 IPsec VPN solution supporting route-based tunnels (VTI/XFRM) and dynamic BGP failover for redundant cloud interconnect links.
- **[SONiC (Software for Open Networking in the Cloud)](https://github.com/sonic-net/SONiC)** [![GitHub_Stars](https://img.shields.io/github/stars/sonic-net/SONiC?style=social&color=white)](https://github.com/sonic-net/SONiC/stargazers) — Linux-based open-source network operating system initiated by Microsoft for bare-metal switches and datacenter edge routers powering hyperscale cloud interconnects.
- **[Submariner](https://github.com/submariner-io/submariner)** [![GitHub_Stars](https://img.shields.io/github/stars/submariner-io/submariner?style=social&color=white)](https://github.com/submariner-io/submariner/stargazers) — CNCF open-source tool enabling direct, encrypted Layer 3 networking and service discovery between Kubernetes clusters across different cloud providers and on-premises datacenters.
- **[ExaBGP](https://github.com/Exa-Networks/exabgp)** [![GitHub_Stars](https://img.shields.io/github/stars/Exa-Networks/exabgp?style=social&color=white)](https://github.com/Exa-Networks/exabgp/stargazers) — Programmable Python BGP engine allowing network controllers and health-check scripts to dynamically announce or withdraw cloud interconnect prefixes in real time.
- **[Tinc VPN](https://github.com/gsliepen/tinc)** [![GitHub_Stars](https://img.shields.io/github/stars/gsliepen/tinc?style=social&color=white)](https://github.com/gsliepen/tinc/stargazers) — Decentralized, self-healing open-source mesh VPN daemon that automatically discovers optimal routes between datacenter and cloud nodes.
- **[FD.io VPP (Vector Packet Processing)](https://github.com/FDio/vpp)** [![GitHub_Stars](https://img.shields.io/github/stars/FDio/vpp?style=social&color=white)](https://github.com/FDio/vpp/stargazers) — High-speed user-space packet processing and virtual router stack built on DPDK capable of forwarding tens of millions of packets per second on commodity cloud instances.
- **[LibreSwan](https://github.com/libreswan/libreswan)** [![GitHub_Stars](https://img.shields.io/github/stars/libreswan/libreswan?style=social&color=white)](https://github.com/libreswan/libreswan/stargazers) — Battle-tested open-source IPsec implementation for Linux supporting FIPS-compliant encryption, hardware acceleration, and site-to-site cloud VPN gateways.
- **[WireGuard](https://github.com/WireGuard/wireguard-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-tools?style=social&color=white)](https://github.com/WireGuard/wireguard-tools/stargazers) — Modern, high-speed, cryptographically sound in-kernel VPN tunnel protocol used to build low-overhead encrypted point-to-point interconnects across multi-cloud VPCs.
- **[VyOS](https://github.com/vyos/vyos-1x)** [![GitHub_Stars](https://img.shields.io/github/stars/vyos/vyos-1x?style=social&color=white)](https://github.com/vyos/vyos-1x/stargazers) — Open-source Linux-based network operating system providing enterprise routing (FRR), BGP peering, IPsec/WireGuard site-to-site VPNs, VRF isolation, and firewalling via a unified JunOS-like CLI.
- **[BIRD Internet Routing Daemon](https://github.com/CZ-NIC/bird)** [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/bird?style=social&color=white)](https://github.com/CZ-NIC/bird/stargazers) — High-performance, lightweight open-source routing daemon supporting BGP, OSPF, RIP, BFD, and RPKI route validation, trusted at major Internet Exchange Points (IXPs) and cloud edge routers.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Dedicated-Cloud-Networking&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Dedicated-Cloud-Networking&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Dedicated Cloud Networking**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own networking stack
- 📢 **Share** it with your SRE, DevOps, and Network Engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the [Awesome-Awesome-Awesome](https://github.com/ishandutta2007/Awesome-Awesome-Awesome) curation standards.
