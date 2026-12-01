# CDP and Static Routing Troubleshooting

## My Troubleshooting Experience

This lab began with a familiar problem: **"PC0 cannot ping PC1."** However, there was one significant difference from the previous scenarios: I had no visibility of the network topology.

Before attempting to fix the connectivity issue, I needed to understand the infrastructure I was working with.

I started exploring the network using Cisco IOS show commands, particularly `show cdp neighbors`. As I discovered new devices, I gradually reconstructed and documented the topology, identifying connected interfaces, network segments, and routing information.

At one point, I reached a stage where I could no longer continue tracing the network from PC0's side. Rather than getting stuck, I decided to approach the problem from the opposite direction, starting from PC1 and working my way through the infrastructure.

This allowed me to connect the information gathered from both sides and complete my understanding of the network.

Once I had reconstructed the topology, I reviewed the routing tables and identified the lack of routing information required for end-to-end communication. Since no dynamic routing protocol was configured, I implemented the necessary static routes to establish connectivity between the remote networks.

After completing the routing configuration, I successfully restored communication between PC0 and PC1.

What made this lab particularly interesting to me was having to discover and understand an unfamiliar network before troubleshooting it. It reinforced the importance of network documentation, adaptability, and understanding how an infrastructure operates before making configuration changes.

## Post-Resolution Verification

After reconstructing the network topology and implementing the required static routes, I successfully verified connectivity between both end devices.

![Network Discovery and Troubleshooting Verification](verification/cdp-verification.png)

## Technical Skills Applied

- Cisco Discovery Protocol (CDP)
- Network Discovery and Infrastructure Mapping
- Network Topology Reconstruction
- Cisco IOS Diagnostic Commands
- Interface and Routing Table Analysis
- Static Routing Configuration
- Layer 3 Troubleshooting
- Network Documentation
- Network Fault Isolation
- End-to-End Connectivity Verification

## Project File

[Download Cisco Packet Tracer Activity](CDP-and-Static-Routing-Troubleshooting.pka)
