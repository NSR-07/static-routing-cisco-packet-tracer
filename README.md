# Static Routing for Multi-Department Network (Cisco Packet Tracer)

A Cisco Packet Tracer project that connects four college departments using **static routing** across four Cisco 1841 routers and eight /24 subnets. The network enables full end-to-end communication between EC, Electrical, Computer, and MCA department labs.

> **Course:** Computer Communication and Networking (BTEC13405)  
> **Semester:** IV (EC 2nd Year), 2025–2026  
> **Assignment:** Active Learning Assignment – Router Configuration

---

## Table of Contents

- [Overview](#overview)
- [Network Topology](#network-topology)
- [Subnet Addressing Plan](#subnet-addressing-plan)
- [Router Interface Configuration](#router-interface-configuration)
- [Static Routing Tables](#static-routing-tables)
- [How to Run](#how-to-run)
- [Verification](#verification)
- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [Applications](#applications)
- [Conclusion](#conclusion)

---

## Overview

**Routing** is the process of selecting the best path for data packets to travel from a source to a destination across one or more networks using routers.

This project demonstrates:

- **Packet forwarding** – routers examine the destination IP of each packet and forward it to the correct outgoing interface.
- **Routing tables** – each router stores information about known networks and the next-hop address for each destination.
- **Inter-network communication** – enables communication between different subnets that are not directly connected.

### Static vs. Dynamic Routing

| Static Routing (used in this project) | Dynamic Routing |
|---|---|
| Manually configured by the administrator | Routes learned automatically |
| No routing protocol overhead | Routers exchange info with neighbours |
| Predictable for small networks | Auto-adapts to topology changes |
| Does not auto-adapt to changes | Examples: RIP, OSPF, EIGRP, BGP |
| Command: `ip route <network> <mask> <next-hop>` | Suitable for large, complex networks |

---

## Network Topology

The network uses a **linear WAN backbone** connecting four department routers in series. Each department router serves two LAN subnets (UG/PG labs or Phase 1/Phase 2).

| Department | Router | WAN Link(s) | LAN A | LAN B |
|---|---|---|---|---|
| EC Department | Router0 | 11.0.0.2 | 192.168.1.x (UG Lab) | 192.168.5.x (PG Lab) |
| Electrical Department | Router1 | 11.0.0.3 / 12.0.0.2 | 192.168.2.x (UG Lab) | 192.168.6.x (PG Lab) |
| Computer Department | Router2 | 12.0.0.3 / 13.0.0.2 | 192.168.3.x (Phase 1) | 192.168.7.x (Phase 2) |
| MCA Department | Router3 | 13.0.0.3 | 192.168.4.x (Phase 1) | 192.168.8.x (Phase 2) |

**Summary:** 4 departments · 4 Cisco 1841 routers · 8 LAN subnets (/24) · 3 WAN links.

### Topology / Project Screenshots

![Screenshot 1](images/screenshot-01.png)

![Screenshot 2](images/screenshot-02.png)

![Screenshot 3](images/screenshot-03.png)

![Screenshot 4](images/screenshot-04.png)

![Screenshot 5](images/screenshot-05.png)

![Screenshot 6](images/screenshot-06.png)

![Screenshot 7](images/screenshot-07.png)

![Screenshot 8](images/screenshot-08.png)

![Screenshot 9](images/screenshot-09.png)

![Screenshot 10](images/screenshot-10.png)

![Screenshot 11](images/screenshot-11.png)

![Screenshot 12](images/screenshot-12.png)

![Screenshot 13](images/screenshot-13.png)

---

## Subnet Addressing Plan

**Mask:** `/24` = `255.255.255.0` (254 usable hosts per subnet, satisfying the >200 host requirement).

| # | Subnet Name | Network Address | Subnet Mask | Host Range | Broadcast |
|---|---|---|---|---|---|
| 1 | EC – UG Lab | 192.168.1.0 | 255.255.255.0 | 192.168.1.1 – 192.168.1.254 | 192.168.1.255 |
| 2 | EC – PG Lab | 192.168.5.0 | 255.255.255.0 | 192.168.5.1 – 192.168.5.254 | 192.168.5.255 |
| 3 | Electrical – UG Lab | 192.168.2.0 | 255.255.255.0 | 192.168.2.1 – 192.168.2.254 | 192.168.2.255 |
| 4 | Electrical – PG Lab | 192.168.6.0 | 255.255.255.0 | 192.168.6.1 – 192.168.6.254 | 192.168.6.255 |
| 5 | Computer – Phase 1 | 192.168.3.0 | 255.255.255.0 | 192.168.3.1 – 192.168.3.254 | 192.168.3.255 |
| 6 | Computer – Phase 2 | 192.168.7.0 | 255.255.255.0 | 192.168.7.1 – 192.168.7.254 | 192.168.7.255 |
| 7 | MCA – Phase 1 | 192.168.4.0 | 255.255.255.0 | 192.168.4.1 – 192.168.4.254 | 192.168.4.255 |
| 8 | MCA – Phase 2 | 192.168.8.0 | 255.255.255.0 | 192.168.8.1 – 192.168.8.254 | 192.168.8.255 |
| 9 | R0 ↔ R1 (WAN) | 11.0.0.0 | 255.0.0.0 | 11.0.0.1 – 11.255.255.254 | 11.255.255.255 |
| 10 | R1 ↔ R2 (WAN) | 12.0.0.0 | 255.0.0.0 | 12.0.0.1 – 12.255.255.254 | 12.255.255.255 |
| 11 | R2 ↔ R3 (WAN) | 13.0.0.0 | 255.0.0.0 | 13.0.0.1 – 13.255.255.254 | 13.255.255.255 |

---

## Router Interface Configuration

### Router0 – EC Department (WAN: 11.0.0.2)

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.1.1 | 255.255.255.0 | UG Lab – EC |
| Fa1/0 | 192.168.5.1 | 255.255.255.0 | PG Lab – EC |
| Serial | 11.0.0.2 | 255.0.0.0 | Link to Router1 |

### Router1 – Electrical Department (WAN: 11.0.0.3 / 12.0.0.2)

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.2.1 | 255.255.255.0 | UG Lab – Electrical |
| Fa1/0 | 192.168.6.1 | 255.255.255.0 | PG Lab – Electrical |
| Serial WAN1 | 11.0.0.3 | 255.0.0.0 | From Router0 |
| Serial WAN2 | 12.0.0.2 | 255.0.0.0 | To Router2 |

### Router2 – Computer Department (WAN: 12.0.0.3 / 13.0.0.2)

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.3.1 | 255.255.255.0 | CO Phase 1 |
| Fa1/0 | 192.168.7.1 | 255.255.255.0 | CO Phase 2 |
| Serial WAN1 | 12.0.0.3 | 255.0.0.0 | From Router1 |
| Serial WAN2 | 13.0.0.2 | 255.0.0.0 | To Router3 |

### Router3 – MCA Department (WAN: 13.0.0.3)

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.4.1 | 255.255.255.0 | MCA Phase 1 |
| Fa1/0 | 192.168.8.1 | 255.255.255.0 | MCA Phase 2 |
| Serial | 13.0.0.3 | 255.0.0.0 | From Router2 |

---

## Static Routing Tables

Static routes are configured using:

```cisco
ip route <destination-network> <subnet-mask> <next-hop>
```

### Router0 – Static Routes

| Destination | Mask | Next Hop |
|---|---|---|
| 192.168.2.0 | 255.255.255.0 | 11.0.0.3 |
| 192.168.3.0 | 255.255.255.0 | 11.0.0.3 |
| 192.168.4.0 | 255.255.255.0 | 11.0.0.3 |
| 12.0.0.0 | 255.0.0.0 | 11.0.0.3 |
| 13.0.0.0 | 255.0.0.0 | 11.0.0.3 |
| 192.168.6.0 | 255.255.255.0 | 11.0.0.3 |
| 192.168.7.0 | 255.255.255.0 | 11.0.0.3 |
| 192.168.8.0 | 255.255.255.0 | 11.0.0.3 |

### Router1 – Static Routes

| Destination | Mask | Next Hop |
|---|---|---|
| 192.168.1.0 | 255.255.255.0 | 11.0.0.2 |
| 192.168.3.0 | 255.255.255.0 | 12.0.0.3 |
| 192.168.4.0 | 255.255.255.0 | 12.0.0.3 |
| 13.0.0.0 | 255.0.0.0 | 12.0.0.3 |
| 192.168.5.0 | 255.255.255.0 | 11.0.0.2 |
| 192.168.7.0 | 255.255.255.0 | 12.0.0.3 |
| 192.168.8.0 | 255.255.255.0 | 12.0.0.3 |

### Router2 – Static Routes

| Destination | Mask | Next Hop |
|---|---|---|
| 192.168.2.0 | 255.255.255.0 | 12.0.0.2 |
| 192.168.1.0 | 255.255.255.0 | 12.0.0.2 |
| 192.168.4.0 | 255.255.255.0 | 13.0.0.3 |
| 11.0.0.0 | 255.0.0.0 | 12.0.0.2 |
| 192.168.5.0 | 255.255.255.0 | 12.0.0.2 |
| 192.168.6.0 | 255.255.255.0 | 12.0.0.2 |
| 192.168.8.0 | 255.255.255.0 | 13.0.0.3 |

### Router3 – Static Routes

| Destination | Mask | Next Hop |
|---|---|---|
| 192.168.3.0 | 255.255.255.0 | 13.0.0.2 |
| 192.168.2.0 | 255.255.255.0 | 13.0.0.2 |
| 192.168.1.0 | 255.255.255.0 | 13.0.0.2 |
| 11.0.0.0 | 255.0.0.0 | 12.0.0.2 |
| 12.0.0.0 | 255.0.0.0 | 13.0.0.2 |
| 192.168.5.0 | 255.255.255.0 | 13.0.0.2 |
| 192.168.7.0 | 255.255.255.0 | 13.0.0.2 |

---

## How to Run

1. Install **Cisco Packet Tracer** (version 8.x recommended). See [REQUIREMENTS.md](REQUIREMENTS.md).
2. Clone or download this repository.
3. Open `Static_Routing_4_Departments.pkt` (or `2.pkt`) in Cisco Packet Tracer.
4. Wait for the devices to initialize (link lights turn green).
5. Use a PC in any department to **ping** a PC in another department to verify connectivity.

Example (from a PC in EC UG Lab `192.168.1.x`):

```text
ping 192.168.4.2
```

To inspect routes on a router, open the router CLI and run:

```cisco
enable
show ip route
show ip interface brief
```

---

## Verification

Connectivity was verified using ICMP ping tests between departments:

- EC ↔ Electrical
- EC ↔ Computer
- EC ↔ MCA
- Electrical ↔ Computer
- Electrical ↔ MCA
- Computer ↔ MCA

End-to-end ping tests confirmed successful inter-department communication across all 8 subnets.

---

## Repository Structure

```text
.
├── README.md                              # Project documentation (this file)
├── REQUIREMENTS.md                        # Software and system requirements
├── Static_Routing_4_Departments.pkt       # Cisco Packet Tracer project file
├── 2.pkt                                  # Original Packet Tracer file
└── images/
    ├── screenshot-01.png                  # Project screenshots / topology / results
    ├── ...
    └── screenshot-13.png
```

---

## Requirements

See [REQUIREMENTS.md](REQUIREMENTS.md) for full details.

- Cisco Packet Tracer 8.x (or compatible)
- Windows / Linux / macOS (per Packet Tracer support)
- Basic knowledge of IP addressing and Cisco IOS CLI

---

## Applications

| Area | How routing is used |
|---|---|
| Enterprise networks | Multi-router setups connect departments using static/dynamic routing |
| Internet (BGP) | BGP connects thousands of ISP networks worldwide |
| Campus networks | Labs, hostels & admin segmented into subnets – like this project |
| Hospital networks | ICU, labs, admin kept in separate subnets for security |
| Cloud & data centers | Route traffic to the correct server farm across global infrastructure |
| VPN / Security | Encrypted tunnels route traffic between remote users & corporate nets |

---

## Conclusion

- Built a 4-router, 8-subnet (/24) network in Cisco Packet Tracer.
- Applied /24 subnetting (255.255.255.0) providing 254 usable hosts per subnet (>200 host requirement).
- Configured static routes manually on all 4 routers for full inter-department connectivity.
- Verified connectivity with ping tests between EC, Electrical, Computer, and MCA departments.

---

## License

This project is shared for academic/educational purposes. You may reuse it with attribution.
