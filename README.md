# CyberJay Field Notes

Free field references and browser-based tools for network and security engineers: firewalls, VPNs, routing, switching and load balancers, written from real troubleshooting work.

**Live site:** https://realcyberjay-crypto.github.io/realCyberJay/

Every guide is a single page you can search, save and read offline. Every tool runs in your browser with no install. Only the IP Toolkit sends lookups to free public services; everything else stays on your machine.

## Guides and tools

### Cisco

| | Name | What it covers |
|---|---|---|
| Guide | [OSPF Field Reference](https://realcyberjay-crypto.github.io/CCNA_OSPF/) | Adjacency states, DR/BDR election, cost, LSA types 1–7, multi-area design, summarisation |
| Guide | [RIP Reference](https://realcyberjay-crypto.github.io/CCNA_RIP_Protocol/) | RIP operation, timers, versions and troubleshooting |
| Guide | [HSRP Field Reference](https://realcyberjay-crypto.github.io/CCNA_HSRP/) | First-hop redundancy, election, tracking, VRRP/GLBP, troubleshooting |
| Guide | [VLANs, Trunking, DTP & VTP](https://realcyberjay-crypto.github.io/CCNA_VLAN_Trunking_Access_DTP_VTP/) | 802.1Q tagging, native VLAN hardening, DTP spoofing, the VTP revision risk |
| Guide | [Spanning Tree](https://realcyberjay-crypto.github.io/CCNA_STP_Guide/) | Root election, port roles, RSTP/MSTP, guard features, verification |
| Guide | [DHCP](https://realcyberjay-crypto.github.io/CCNA_DHCP_Guide/) | DHCP operation, relay, options and troubleshooting |
| Guide | [Switch Port Security](https://realcyberjay-crypto.github.io/CCNA_Port_Security_Guide/) | DHCP snooping, Dynamic ARP Inspection, 802.1X, port security |
| Guide | [Access Control Lists](https://realcyberjay-crypto.github.io/Cisco_Access_Control_list/) | ACL types, wildcard masks, placement, with decoder and calculator tools |
| Tool | [ASA Tunnel Explorer](https://realcyberjay-crypto.github.io/Cisco_ASA_Tunnel_Analysis/) | Paste a running-config and see every section for one VPN peer, parsed locally |

### Palo Alto Networks

| | Name | What it covers |
|---|---|---|
| Guide | [PAN-OS Field Reference](https://realcyberjay-crypto.github.io/Palo_Alto_Troubleshooting_Guide/) | Concepts, commands, configuration and troubleshooting for PAN-OS |
| Runbook | [PAN-OS Upgrade](https://realcyberjay-crypto.github.io/Palo_Alto_Upgrade_Guide/) | HA and standalone upgrades with CLI and GUI paths |
| Design | [Network Design Studio](https://realcyberjay-crypto.github.io/Network_Design_Studio/) | Network designer + firewall rule builder: 30 templates (SD-WAN, MPLS, Zscaler, load balancers, cloud), least-privilege policy export for PAN-OS / FortiGate / Check Point, Word HLD, glossary |

### Fortinet

| | Name | What it covers |
|---|---|---|
| Guide | [FortiGate HA Topology Design](https://realcyberjay-crypto.github.io/fortigate-ha-topology-design-reference/) | Active/passive HA with multiple ISPs, cabling, configs, failure scenarios |
| Tool | [FortiGate Health](https://realcyberjay-crypto.github.io/FortiGate_Health/) | Reads a live session log and analyses device health, SD-WAN, BGP and IPsec |

### F5

| | Name | What it covers |
|---|---|---|
| Runbook | [F5 BIG-IP Upgrade](https://realcyberjay-crypto.github.io/F5_Upgrade_Runbook/) | Standby-first rolling upgrade for HA pairs, with a sign-off checklist |

### Multi-vendor

| | Name | What it covers |
|---|---|---|
| Tool | [Where Am I — Field Toolkit](https://realcyberjay-crypto.github.io/Where_Am_I_Field_Toolkit/) | Turns pasted ARP, routing and interface output into a topology, plus ping, traceroute and IPsec analysis |
| Tool | [IP Toolkit](https://realcyberjay-crypto.github.io/IP_Toolkit/) | Open ports, CVEs, BGP/RPKI, owner and abuse contact for public IPs (uses online lookups) |
| Guide | [Hunting Silent Packet Drops](https://realcyberjay-crypto.github.io/Palo_Forti_Silent_Packet_Drop/) | Finding traffic a firewall drops without logging, on Palo Alto and FortiGate |

## About

Built by CyberJay, a network and security engineer with about 20 years in enterprise networks, now working on the security side. Everything is checked against vendor documentation where possible, but always test in your own environment before making changes in production.

## Corrections and contact

Spotted a mistake or something unclear? Open an issue in the relevant repository or get in touch:

- X: [@Real_CyberJay](https://x.com/Real_CyberJay)
- LinkedIn: [CyberJay](https://www.linkedin.com/in/cyber-jay-20b447392)
- GitHub: [realcyberjay-crypto](https://github.com/realcyberjay-crypto)

Everything here is free and always will be.
