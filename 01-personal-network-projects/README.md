# Enterprise Network Design, Implementation and Security

## Project Overview

An independently developed networking project focused on designing, implementing, securing, and validating a simulated enterprise network using Cisco Packet Tracer.

Through this project, I applied my knowledge of routing and switching, network segmentation, IP services, link aggregation, and network security. I also incorporated Cisco network configuration best practices to improve infrastructure security, reliability, and manageability.

The main objective was to integrate multiple networking technologies into a functional infrastructure while strengthening my configuration, verification, and troubleshooting skills.

## Network Topology

![Enterprise Network Topology](screenshots/network-topology.png)

## Technologies Implemented

### Routing and Switching

### Routing and Switching

- IPv4 Addressing and Subnetting
- VLANs and Network Segmentation
- Inter-VLAN Routing
- Layer 2 and Layer 3 Switching
- Open Shortest Path First (OSPF)
- Spanning Tree Protocol (STP)
- EtherChannel
- Port Aggregation Protocol (PAgP)
- Link Aggregation Control Protocol (LACP)

### IP Services

- Dynamic Host Configuration Protocol (DHCP)
- Domain Name System (DNS)
- Network Address Translation (NAT)
- Port Address Translation (PAT)

### Network Security

- Access Control Lists (ACLs)
- Switch Port Security
- DHCP Snooping
- Dynamic ARP Inspection (DAI)
- Secure Shell (SSH)

### Network Hardening and Best Practices

- Administrative shutdown of unused interfaces
- Descriptive interface naming
- Secure remote device management
- Network segmentation
- Layer 2 security mechanisms
- Consistent device configuration and documentation

## Device Configurations

Selected Cisco IOS configurations are available for technical review.

| Device | Role | Configuration |
|---|---|---|
| MLS1 | Layer 3 Edge Switch | [View Configuration](configurations/MLS1-Edge-Multilayer-Switch.cfg) |
| SW1 | PAgP EtherChannel Switch | [View Configuration](configurations/SW1-PAgP-Switch.cfg) |
| SW2 | LACP EtherChannel Switch | [View Configuration](configurations/SW2-LACP-Switch.cfg) |

## Network Verification

### Routing and OSPF Verification

The routing infrastructure is evaluated through OSPF neighbor relationships, dynamic route learning, routing table analysis, and inter-VLAN connectivity tests.

These verification outputs provide insight into the Layer 3 implementation and the integration of dynamic routing within the enterprise network.

| Verification | Technical Evidence |
|---|---|
| OSPF Adjacencies and Dynamic Routing | [View OSPF Verification](verification/ospf-verification.txt) |
| IP Routing Table | [View Routing Table](verification/ip-routing-table.txt) |
| Inter-VLAN Routing | [View Inter-VLAN Verification](verification/inter-vlan-routing.txt) |

## Tools

- Cisco Packet Tracer
- Cisco IOS CLI
- Ubuntu Linux
- Git and GitHub

## Project File

[Download Cisco Packet Tracer Project](Enterprise-Network.pkt)
