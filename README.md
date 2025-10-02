# Small Office Network Lab (Packet Tracer)

This lab simulates a small office LAN environment using Cisco Packet Tracer. A router connects to a switch, which connects to three PCs. The network was configured with static IPs, connectivity was verified with ping, and DHCP was implemented to automate IP assignment.

## Topology
- Router (Gateway: 192.168.1.1/24)
- Switch (2960)
- 3 PCs (DHCP/Static IPs in 192.168.1.0/24)

## Key Tasks
- Configured router interface and enabled it.
- Assigned static IPs to PCs and verified connectivity.
- Saved router configuration.
- Tested ping between PCs and router.
- Configured router as a DHCP server.
- Verified DHCP lease on PC1 (successful request).

## Screenshots
![Devices Connected](devices-connected.png)  
![Router Enabled](router-enabled.png)  
![Router Config Saved](router-config-saved.png)  
![PC1 IP](pc1-ip.png)  
![PC2 IP](pc2-ip.png)  
![PC3 IP](pc3-ip.png)  
![Ping PC1 to PC2](ping-pc1-to-pc2.png)  
![Ping PC1 to Router](ping-pc1-to-router.png)  
![DHCP Config](dhcp-config.png)  
![PC1 DHCP Success](pc1-dhcp-success.png)
