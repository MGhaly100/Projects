# Enterprise Network Design for ITI: Smart Village & New Capital Branches

CCNA capstone project (Group 6), Cloud Architecture 47, Smart Village, Information Technology Institute (ITI).

The project is an enterprise network that connects two branches, Smart Village (main branch) and New Capital. It was designed, configured and tested in Cisco Packet Tracer.

![Network Topology](Topology/Project_Topology.png)

## Project Team

- Mahmoud El Sayed Ghaly
- Ahmed Abu-Elata Abdelghafar
- Begad Mohamed Habib
- Mohamed Salah Fayyad

**Supervised by:** Eng. Ekram Abdelwahab Nour

## What Was Implemented

| Requirement | Implementation |
|---|---|
| VLSM | `172.16.0.0/20` split into Smart Village `172.16.0.0/21`, New Capital `172.16.8.0/22`, and `172.16.12.0/22` reserved for future expansion |
| OSPF | 4 WAN routers connected by /30 serial links, all in Area 0 |
| VLANs and ROAS | 5 VLANs at each branch, inter-VLAN routing with Router-on-a-Stick on the branch routers |
| DHCP | Standalone DHCP servers, with DHCP relay configured on the routers |
| AAA | RADIUS server for device authentication, with a local administrator account as backup |
| Passwords | Line and privileged EXEC (enable) passwords configured as required by the project brief |
| Static NAT | Web server published with the public address `50.50.50.2`, configured on R1 |
| EtherChannel | Link aggregation between Core-S1 and Core-S2 at Smart Village, and between the core switch and each access switch at New Capital |
| HSRP | R1 (active) and R2 (standby) at Smart Village, R3 (active) and R4 (standby) at New Capital |
| SSH | Configured on the router for secure remote access |
| Documentation | Step-by-step document with screenshots and explanations |

## Network Overview

### Branches

- **Smart Village (main branch):** routers R1 and R2, two Layer 2 distribution switches (Core-S1, Core-S2), three access switches, and the servers: DHCP_SV, RADIUS and Web.
- **New Capital:** routers R3 and R4, one Layer 2 distribution switch, three access switches, and the DHCP_NC server.

### WAN links (OSPF Area 0)

| Link | Subnet |
|---|---|
| R1 - R3 | `20.20.20.0/30` |
| R1 - R4 | `30.30.30.0/30` |
| R2 - R3 | `40.40.40.0/30` |
| R2 - R4 | `60.60.60.0/30` |

### VLANs and addressing

| VLAN | Name | Smart Village | New Capital |
|---|---|---|---|
| 10 | STUDENTS | `172.16.0.0/23` | `172.16.8.0/24` |
| 20 | GUESTS | `172.16.2.0/23` | `172.16.9.0/24` |
| 30 | STAFF | `172.16.4.0/24` | `172.16.10.0/24` |
| 40 | SERVERS | `172.16.5.0/28` | `172.16.11.0/28` |
| 99 | MANAGEMENT | `172.16.5.16/28` | `172.16.11.16/28` |

In every VLAN, the first three usable addresses are used for gateway redundancy: router 1, router 2, and the HSRP virtual IP (for example `172.16.4.1`, `172.16.4.2` and `172.16.4.3` in the Smart Village STAFF VLAN). End devices use the HSRP virtual IP as their default gateway.

### Servers (static IPs)

| Server | IP address | Default gateway |
|---|---|---|
| DHCP_SV | `172.16.5.4` | `172.16.5.3` |
| RADIUS | `172.16.5.5` | `172.16.5.3` |
| Web Server | `172.16.5.6` | `172.16.5.3` |
| DHCP_NC | `172.16.11.4` | `172.16.11.3` |

## Simulation Video

[`Video/CCNA_Project_Simulation.mp4`](Video/CCNA_Project_Simulation.mp4)

The video shows:

- DHCP: clients get their IP addresses automatically
- Routing: a PC in New Capital reaches a PC in Smart Village
- Static NAT: a New Capital user opens the web server through `50.50.50.2`
- SSH and AAA: router login through RADIUS, then through the local admin account when the RADIUS server is down
- HSRP: the active router fails and the standby router takes over
- EtherChannel: one link fails and the other keeps carrying traffic

## Repository Structure

```
.
├── README.md
├── Docs/
│   ├── CCNA_Project_Documentation.pdf
│   └── CCNA_Project_Documentation.docx
├── Packet_Tracer/
│   └── CCNA_Project.pkt
├── Topology/
│   └── Project_Topology.png
└── Video/
    └── CCNA_Project_Simulation.mp4
```

## How to Use

1. Install Cisco Packet Tracer.
2. Open `Packet_Tracer/CCNA_Project.pkt`.
3. Read `Docs/CCNA_Project_Documentation.pdf` for the configuration steps of each feature, with screenshots.
