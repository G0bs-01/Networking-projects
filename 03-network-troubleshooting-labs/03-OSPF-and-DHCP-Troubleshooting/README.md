# OSPF and DHCP Troubleshooting

## My Troubleshooting Experience

This lab presented the same initial problem as the previous scenarios: **"PC0 cannot ping PC1."**

I began with a series of connectivity tests to determine how far traffic could travel across the network. After identifying that PC0 was unable to communicate beyond its local network, I decided to inspect its IP configuration.

While reviewing the configuration, I noticed that the PC had been assigned an incorrect default gateway. Since the device was receiving its network settings dynamically through DHCP, I knew that manually changing its configuration would not address the actual source of the problem.

Instead, I accessed R1, which was acting as the DHCP server, and corrected the default gateway configuration in the corresponding DHCP pool.

After resolving the DHCP issue, PC0 was able to communicate beyond its local network. However, the original connectivity problem was still present.

Based on my experience with previous troubleshooting labs, I moved directly to investigating the routing infrastructure and reviewing the OSPF configuration.

I discovered that an interface connecting two routers had been configured as passive, preventing them from establishing an OSPF adjacency and exchanging routing information.

Once I corrected the passive-interface configuration, the OSPF adjacency was successfully established, the missing routes were learned, and end-to-end connectivity was restored.

This lab reinforced the importance of addressing problems at their source rather than simply correcting their symptoms. It also allowed me to apply knowledge gained from previous troubleshooting scenarios, making my diagnostic process more efficient and focused.

## Connectivity Verification

After correcting the DHCP and OSPF configurations, I verified that end-to-end communication was successfully restored.

![End-to-End Connectivity Verification](verification/end-to-end-connectivity.png)

## Technical Skills Applied

- DHCP Server and Pool Configuration
- IPv4 Addressing and Default Gateway Troubleshooting
- Inter-VLAN Routing
- OSPF Dynamic Routing
- OSPF Neighbor Adjacency Troubleshooting
- Passive Interface Configuration
- Routing Table Analysis
- Network Fault Isolation
- Root Cause Analysis
- End-to-End Connectivity Verification

## Project File

[Download Cisco Packet Tracer Lab](OSPF-and-DHCP-Troubleshooting.pkt)
