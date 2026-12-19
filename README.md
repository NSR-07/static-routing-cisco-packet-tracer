# Static Routing for Multi-Department Network (Cisco Packet Tracer)

A Cisco Packet Tracer project that connects four college departments using **static routing** across four Cisco 1841 routers and eight /24 subnets. The setup enables full end-to-end communication between EC, Electrical, Computer, and MCA department labs.

> **Course:** Computer Communication and Networking (BTEC13405)  
> **Semester:** IV (EC 2nd Year), 2025–2026  
> **Assignment:** Active Learning Assignment – Router Configuration

---

## Project Overview

| Item | Details |
|---|---|
| Project title | Static Routing for Multi-Department Network |
| Tool | Cisco Packet Tracer (8.x recommended) |
| Routing type | Static routing (`ip route`) |
| Routers | 4 × Cisco 1841 |
| Departments | EC, Electrical, Computer, MCA |
| LAN subnets | 8 × /24 |
| WAN links | 3 (serial) |
| Goal | Full inter-department connectivity across all subnets |

### What is Routing?

| Concept | Description |
|---|---|
| Routing | Selecting the best path for packets to travel from source to destination across networks. |
| Packet forwarding | Router checks destination IP and forwards packet to the correct outgoing interface. |
| Routing table | Stores known networks and next-hop information. |
| Static routing | Routes are manually configured by admin; predictable for small networks. |

### Static vs Dynamic Routing

| Feature | Static Routing (Used) | Dynamic Routing |
|---|---|---|
| Configuration | Manual (`ip route`) | Learned automatically via protocols |
| Overhead | No protocol overhead | Routing updates consume bandwidth |
| Adaptability | No auto change on failure | Adapts to topology changes |
| Best for | Small/stable networks | Large/complex networks |
| Examples | This project | RIP, OSPF, EIGRP, BGP |

---

## Network Topology

![Network Topology](images/network-topology.png)

### Topology Summary

| Department | Router | LAN A (Subnet) | LAN B (Subnet) | WAN IP(s) |
|---|---|---|---|---|
| EC Department | Router0 | 192.168.1.0/24 (UG Lab) | 192.168.5.0/24 (PG Lab) | 11.0.0.2 |
| Electrical Department | Router1 | 192.168.2.0/24 (UG Lab) | 192.168.6.0/24 (PG Lab) | 11.0.0.3, 12.0.0.2 |
| Computer Department | Router2 | 192.168.3.0/24 (Phase 1) | 192.168.7.0/24 (Phase 2) | 12.0.0.3, 13.0.0.2 |
| MCA Department | Router3 | 192.168.4.0/24 (Phase 1) | 192.168.8.0/24 (Phase 2) | 13.0.0.3 |

---

## IP Addressing / Subnet Plan

**Subnet mask (LAN):** `255.255.255.0` (`/24`) — 254 usable hosts per subnet.

| # | Subnet Name | Network | Mask | Gateway (Router) | Host Range | Broadcast |
|---:|---|---|---|---|---|---|
| 1 | EC – UG Lab | 192.168.1.0 | 255.255.255.0 | 192.168.1.1 | 192.168.1.1 – 192.168.1.254 | 192.168.1.255 |
| 2 | EC – PG Lab | 192.168.5.0 | 255.255.255.0 | 192.168.5.1 | 192.168.5.1 – 192.168.5.254 | 192.168.5.255 |
| 3 | Electrical – UG Lab | 192.168.2.0 | 255.255.255.0 | 192.168.2.1 | 192.168.2.1 – 192.168.2.254 | 192.168.2.255 |
| 4 | Electrical – PG Lab | 192.168.6.0 | 255.255.255.0 | 192.168.6.1 | 192.168.6.1 – 192.168.6.254 | 192.168.6.255 |
| 5 | Computer – Phase 1 | 192.168.3.0 | 255.255.255.0 | 192.168.3.1 | 192.168.3.1 – 192.168.3.254 | 192.168.3.255 |
| 6 | Computer – Phase 2 | 192.168.7.0 | 255.255.255.0 | 192.168.7.1 | 192.168.7.1 – 192.168.7.254 | 192.168.7.255 |
| 7 | MCA – Phase 1 | 192.168.4.0 | 255.255.255.0 | 192.168.4.1 | 192.168.4.1 – 192.168.4.254 | 192.168.4.255 |
| 8 | MCA – Phase 2 | 192.168.8.0 | 255.255.255.0 | 192.168.8.1 | 192.168.8.1 – 192.168.8.254 | 192.168.8.255 |
| 9 | R0 ↔ R1 (WAN) | 11.0.0.0 | 255.0.0.0 | - | 11.0.0.1 – 11.255.255.254 | 11.255.255.255 |
| 10 | R1 ↔ R2 (WAN) | 12.0.0.0 | 255.0.0.0 | - | 12.0.0.1 – 12.255.255.254 | 12.255.255.255 |
| 11 | R2 ↔ R3 (WAN) | 13.0.0.0 | 255.0.0.0 | - | 13.0.0.1 – 13.255.255.254 | 13.255.255.255 |

---

## Router Interface Configuration

### Router0 – EC Department

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.1.1 | 255.255.255.0 | EC UG Lab |
| Fa1/0 | 192.168.5.1 | 255.255.255.0 | EC PG Lab |
| Serial (WAN) | 11.0.0.2 | 255.0.0.0 | Router1 |

### Router1 – Electrical Department

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.2.1 | 255.255.255.0 | Electrical UG Lab |
| Fa1/0 | 192.168.6.1 | 255.255.255.0 | Electrical PG Lab |
| Serial (WAN1) | 11.0.0.3 | 255.0.0.0 | Router0 |
| Serial (WAN2) | 12.0.0.2 | 255.0.0.0 | Router2 |

### Router2 – Computer Department

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.3.1 | 255.255.255.0 | Computer Phase 1 |
| Fa1/0 | 192.168.7.1 | 255.255.255.0 | Computer Phase 2 |
| Serial (WAN1) | 12.0.0.3 | 255.0.0.0 | Router1 |
| Serial (WAN2) | 13.0.0.2 | 255.0.0.0 | Router3 |

### Router3 – MCA Department

| Interface | IP Address | Subnet Mask | Connected To |
|---|---|---|---|
| Fa0/0 | 192.168.4.1 | 255.255.255.0 | MCA Phase 1 |
| Fa1/0 | 192.168.8.1 | 255.255.255.0 | MCA Phase 2 |
| Serial (WAN) | 13.0.0.3 | 255.0.0.0 | Router2 |

---

## Static Routing Configuration

**Command format:**

```cisco
ip route <destination-network> <subnet-mask> <next-hop>
```

### Router0 – Static Routes

| Destination Network | Mask | Next Hop | Purpose |
|---|---|---|---|
| 192.168.2.0 | 255.255.255.0 | 11.0.0.3 | Reach Electrical UG Lab |
| 192.168.6.0 | 255.255.255.0 | 11.0.0.3 | Reach Electrical PG Lab |
| 192.168.3.0 | 255.255.255.0 | 11.0.0.3 | Reach Computer Phase 1 |
| 192.168.7.0 | 255.255.255.0 | 11.0.0.3 | Reach Computer Phase 2 |
| 192.168.4.0 | 255.255.255.0 | 11.0.0.3 | Reach MCA Phase 1 |
| 192.168.8.0 | 255.255.255.0 | 11.0.0.3 | Reach MCA Phase 2 |
| 12.0.0.0 | 255.0.0.0 | 11.0.0.3 | Reach R1–R2 WAN |
| 13.0.0.0 | 255.0.0.0 | 11.0.0.3 | Reach R2–R3 WAN |

### Router1 – Static Routes

| Destination Network | Mask | Next Hop | Purpose |
|---|---|---|---|
| 192.168.1.0 | 255.255.255.0 | 11.0.0.2 | Reach EC UG Lab |
| 192.168.5.0 | 255.255.255.0 | 11.0.0.2 | Reach EC PG Lab |
| 192.168.3.0 | 255.255.255.0 | 12.0.0.3 | Reach Computer Phase 1 |
| 192.168.7.0 | 255.255.255.0 | 12.0.0.3 | Reach Computer Phase 2 |
| 192.168.4.0 | 255.255.255.0 | 12.0.0.3 | Reach MCA Phase 1 |
| 192.168.8.0 | 255.255.255.0 | 12.0.0.3 | Reach MCA Phase 2 |
| 13.0.0.0 | 255.0.0.0 | 12.0.0.3 | Reach R2–R3 WAN |

### Router2 – Static Routes

| Destination Network | Mask | Next Hop | Purpose |
|---|---|---|---|
| 192.168.1.0 | 255.255.255.0 | 12.0.0.2 | Reach EC UG Lab |
| 192.168.5.0 | 255.255.255.0 | 12.0.0.2 | Reach EC PG Lab |
| 192.168.2.0 | 255.255.255.0 | 12.0.0.2 | Reach Electrical UG Lab |
| 192.168.6.0 | 255.255.255.0 | 12.0.0.2 | Reach Electrical PG Lab |
| 192.168.4.0 | 255.255.255.0 | 13.0.0.3 | Reach MCA Phase 1 |
| 192.168.8.0 | 255.255.255.0 | 13.0.0.3 | Reach MCA Phase 2 |
| 11.0.0.0 | 255.0.0.0 | 12.0.0.2 | Reach R0–R1 WAN |

### Router3 – Static Routes

| Destination Network | Mask | Next Hop | Purpose |
|---|---|---|---|
| 192.168.1.0 | 255.255.255.0 | 13.0.0.2 | Reach EC UG Lab |
| 192.168.5.0 | 255.255.255.0 | 13.0.0.2 | Reach EC PG Lab |
| 192.168.2.0 | 255.255.255.0 | 13.0.0.2 | Reach Electrical UG Lab |
| 192.168.6.0 | 255.255.255.0 | 13.0.0.2 | Reach Electrical PG Lab |
| 192.168.3.0 | 255.255.255.0 | 13.0.0.2 | Reach Computer Phase 1 |
| 192.168.7.0 | 255.255.255.0 | 13.0.0.2 | Reach Computer Phase 2 |
| 11.0.0.0 | 255.0.0.0 | 12.0.0.2 | Reach R0–R1 WAN |
| 12.0.0.0 | 255.0.0.0 | 13.0.0.2 | Reach R1–R2 WAN |

---

## Verification (Ping Test)

![Ping Output](images/ping-output.png)

### Sample Connectivity Tests

| Source | Destination | Expected Result |
|---|---|---|
| EC UG Lab (192.168.1.x) | Electrical UG Lab (192.168.2.x) | Success |
| EC UG Lab (192.168.1.x) | Computer Phase 1 (192.168.3.x) | Success |
| EC UG Lab (192.168.1.x) | MCA Phase 1 (192.168.4.x) | Success |
| Electrical PG Lab (192.168.6.x) | MCA Phase 2 (192.168.8.x) | Success |
| Computer Phase 2 (192.168.7.x) | EC PG Lab (192.168.5.x) | Success |

### Useful Verification Commands

```cisco
enable
show ip interface brief
show ip route
ping <destination-ip>
tracert <destination-ip>
```

---

## How to Run

| Step | Action |
|---:|---|
| 1 | Install Cisco Packet Tracer 8.x (see `REQUIREMENTS.md`). |
| 2 | Download/clone this repository. |
| 3 | Open `Static_Routing_4_Departments.pkt` (or `2.pkt`) in Cisco Packet Tracer. |
| 4 | Wait for links/devices to come up (green indicators). |
| 5 | Ping from one department PC to another department PC to verify connectivity. |

---

## Repository Structure

```text
.
├── README.md                              # Project documentation
├── REQUIREMENTS.md                        # Software/system requirements
├── Static_Routing_4_Departments.pkt       # Cisco Packet Tracer project file
├── 2.pkt                                  # Original Packet Tracer file
└── images/
    ├── network-topology.png               # Network topology screenshot
    └── ping-output.png                    # Ping/verification output screenshot
```

## Files

| File | Description |
|---|---|
| `Static_Routing_4_Departments.pkt` | Main Packet Tracer project file |
| `2.pkt` | Original Packet Tracer file |
| `README.md` | Project documentation |
| `REQUIREMENTS.md` | Requirements and setup notes |
| `images/network-topology.png` | Network topology image |
| `images/ping-output.png` | Ping/CLI output image |

---

## Result

- Built a 4-router, 8-subnet static routing network in Cisco Packet Tracer.
- Configured interfaces and next-hop static routes on all routers.
- Verified successful inter-department communication using ping tests.
