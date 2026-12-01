# VLAN and Inter-VLAN Troubleshooting

## My Troubleshooting Experience

This lab started with a single piece of information: **"PC0 can't ping PC1."**

There was no additional information about the issue, so I started by reproducing the problem. After confirming that PC0 could not reach PC1, I tested connectivity to its own default gateway, which also failed.

I began reviewing the routing tables and the inter-VLAN routing configuration. During this process, I noticed that the network was using the legacy inter-VLAN routing method. I decided to migrate the configuration to Router-on-a-Stick, using router subinterfaces and IEEE 802.1Q encapsulation.

After implementing the changes, I tested connectivity again. Although PC0 still could not reach PC1, it was now able to reach PC1's default gateway. This gave me a better understanding of where the remaining problem could be.

I then performed a ping from PC1 to its own default gateway, which failed. After reviewing the routing configuration again, I shifted my attention to the switching infrastructure.

While inspecting the switches, I discovered incorrect switchport configurations related to VLAN assignments and trunking. I corrected the affected interfaces and configured the necessary trunk links to allow VLAN traffic to travel properly across the network.

After making these changes, I successfully restored end-to-end connectivity between both PCs.

One of the most valuable lessons from this lab was understanding that a connectivity issue can have multiple underlying causes. Resolving the routing issue was only part of the solution, and the results of each connectivity test helped me determine where to investigate next.

## Connectivity Verification

After completing the configuration changes, I verified that communication between the affected devices was successfully restored.

![End-to-End Connectivity Verification](verification/end-to-end-connectivity.png)

## Technical Skills Applied

- Layer 2 and Layer 3 Troubleshooting
- VLAN Configuration
- Legacy Inter-VLAN Routing
- Router-on-a-Stick
- IEEE 802.1Q Encapsulation
- Access and Trunk Port Configuration
- Routing Table Analysis
- Network Fault Isolation
- Root Cause Analysis
- End-to-End Connectivity Verification

## Project File

[Download Cisco Packet Tracer Lab](VLAN-and-Inter-VLAN-Troubleshooting.pkt)
