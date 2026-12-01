# VLAN and OSPF Troubleshooting

## My Troubleshooting Experience

Once again, I was presented with a simple connectivity issue: **"PC0 cannot ping PC1."**

I started by reproducing the problem and testing connectivity to PC0's default gateway. Neither test was successful.

My first approach was to verify PC0's IP configuration and the corresponding IP address on R1. Since both configurations were correct, I turned my attention to the switching infrastructure.

While inspecting S0, I discovered that the VLAN assigned to PC0 had not been created on the switch. After adding the missing VLAN, PC0 was able to communicate with its default gateway. However, end-to-end connectivity was still unavailable.

At this point, I began testing connectivity progressively across the network. PC0 could reach R2 but not R3. Interestingly, R2 could communicate with R3 directly, which led me to investigate the routing tables and the dynamic routing protocol rather than the physical connectivity between the routers.

While reviewing the OSPF configuration, I discovered that the interface connecting R2 to R3 had been configured as a passive interface. This prevented OSPF Hello packets from being exchanged over the link, stopping the routers from establishing an adjacency and exchanging routing information.

I removed the passive-interface configuration from the affected interface, allowing the OSPF adjacency to form and the missing routes to populate the routing tables.

After these changes, I successfully restored end-to-end connectivity between PC0 and PC1.

What I particularly enjoyed about this lab was the process of narrowing down the problem one network segment at a time. Instead of making configuration changes based on assumptions, I used the results of each connectivity test to guide my investigation, eventually identifying two separate issues at different layers of the network.

## Connectivity Verification

Following the VLAN and OSPF configuration corrections, I verified that end-to-end communication was successfully restored.

![End-to-End Connectivity Verification](verification/end-to-end-connectivity.png)

## Technical Skills Applied

- Layer 2 and Layer 3 Troubleshooting
- VLAN Configuration and Verification
- Inter-VLAN Routing
- OSPF Dynamic Routing
- OSPF Neighbor Adjacency Troubleshooting
- Passive Interface Configuration
- Routing Table Analysis
- Progressive Connectivity Testing
- Network Fault Isolation
- Root Cause Analysis

## Project File

[Download Cisco Packet Tracer Lab](VLAN-and-OSPF-Troubleshooting.pkt)
