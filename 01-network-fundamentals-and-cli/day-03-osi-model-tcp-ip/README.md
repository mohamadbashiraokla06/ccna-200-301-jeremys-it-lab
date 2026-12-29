# Day 3 Lab — OSI Model & TCP/IP Suite

> **Scope:** Traffic inspection & protocol analysis lab using Cisco Packet Tracer **Simulation Mode** (pre-configured lab topology from Jeremy's IT Lab — no new CLI configuration tasks required).

## Objective
Read basic network addressing diagrams and observe how **encapsulation** maps to the **OSI** and **TCP/IP** models by inspecting live **STP**, **OSPF**, and **DHCP** PDUs in Simulation Mode.

## Topology Screenshot
![Day 3 Topology](./topology.png)

## Addressing & Network Overview

| Network / Subnet | Device / Interface | IP Address | Notes |
| :--- | :--- | :--- | :--- |
| `192.168.1.0/24` | `R1` (`G0/0`) | `192.168.1.1` | LAN gateway interface (GigabitEthernet — 1 Gbps) |
| `192.168.1.0/24` | `Server1` | `192.168.1.100` | LAN server |
| `192.168.1.0/24` | `PC1` | Assigned via DHCP | Renewed during testing with `ipconfig /release` & `/renew` |
| `192.168.1.0/24` | `Switch1`, `Switch2` | — | Layer 2 LAN switching (`G` = 1 Gbps, `F` = 100 Mbps interfaces) |
| `10.0.0.0/24` | `R1` (`G0/1`) | `10.0.0.1` | Inter-router link |
| `10.0.0.0/24` | `R2` (`G0/0`) | `10.0.0.2` | Inter-router link |

## Traffic Inspection Results (Simulation Mode)

| Protocol | Originating Device | Active OSI Layers Observed | Key Encapsulation Observations |
| :--- | :--- | :--- | :--- |
| **STP** | `Switch2` | Layer 2, Layer 1 | PDU encapsulated into an **IEEE 802.3 Ethernet** frame (Layer 2) and forwarded out physical ports (Layer 1) |
| **OSPF** | `R1` | Layer 3, Layer 2, Layer 1 | Routing traffic includes Layer 3 header (**source & destination IP addresses**) plus Layer 2 and Layer 1 |
| **DHCP** | `PC1` | Layer 7, Layer 4, Layer 3, Layer 2, Layer 1 | Layers 5–6 are absent because **TCP/IP** merges OSI Layers 5–7 into the **Application layer**; Layer 4 encapsulates the PDU into a **UDP segment** |

## Commands Used (PC1 Command Prompt)

```text
ipconfig
ipconfig /release
ipconfig /renew
```

- `ipconfig /release` and `ipconfig /renew` trigger fresh DHCP traffic that can be captured and inspected step-by-step in Simulation Mode.

## Status
- [x] Opened pre-configured Day 3 lab topology and reviewed subnet/interface labels
- [x] Inspected STP (L2–L1) and OSPF (L3–L1) PDUs in Simulation Mode
- [x] Generated and inspected DHCP traffic (L7, L4 UDP, L3–L1) from `PC1`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | OSI Model | Day 3 Lab](http://www.youtube.com/watch?v=7nmYoL0t2tU)