# Requirements

## Software

| Software | Version | Purpose |
|---|---|---|
| **Cisco Packet Tracer** | 8.0 or later (8.2+ recommended) | Open and simulate the `.pkt` network topology |
| **Web Browser / Image Viewer** (optional) | Any | View screenshots in `images/` |

### Cisco Packet Tracer

- Download: https://www.netacad.com/courses/packet-tracer (Cisco Networking Academy account required; free)
- Supported OS: Windows, Linux (Ubuntu), macOS
- Minimum RAM: 4 GB (8 GB recommended)
- Disk space: ~1 GB free

## Project Files

- `Static_Routing_4_Departments.pkt` – main Cisco Packet Tracer project file (open this)
- `2.pkt` – original project file (same topology)

## Knowledge Prerequisites

To understand and reproduce this project, you should be familiar with:

- IPv4 addressing and subnetting (/24 masks)
- Basic router concepts (interfaces, gateways, next hop)
- Cisco IOS CLI basics (`enable`, `configure terminal`, `interface`, `ip address`, `no shutdown`)
- Static routing concept and command: `ip route <network> <mask> <next-hop>`
- Basic verification commands: `ping`, `show ip route`, `show ip interface brief`

## Hardware (Simulated in Packet Tracer)

| Device | Model | Quantity |
|---|---|---|
| Router | Cisco 1841 | 4 |
| Switch | Cisco 2960 (or equivalent) | 8 (one per subnet, as used in topology) |
| End devices | PCs / Laptops | As needed per lab (min. 1 per subnet for testing) |
| Cables | Copper straight-through, Serial DCE/DTE | As per topology |

## How to Verify the Setup

1. Open the `.pkt` file in Cisco Packet Tracer.
2. Confirm all router interfaces are `up/up` (`show ip interface brief`).
3. Confirm static routes are present (`show ip route` shows `S` entries).
4. Ping across departments (e.g., EC host `192.168.1.x` → MCA host `192.168.4.x`).
