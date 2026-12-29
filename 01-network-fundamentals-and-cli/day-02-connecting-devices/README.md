# Day 2 Lab — Connecting Devices (Interfaces & Cables)

> **Scope:** Cabling & physical-layer lab (no CLI configurations or IP addressing yet; Auto MDI-X is assumed disabled/unsupported).

## Objective
Connect PCs, servers, switches, and routers using the appropriate copper or fiber optic cabling based on device pinouts (Tx/Rx) and link distances.

## Topology Screenshot
![Day 2 Topology](./topology.png)

## Pinout Rule (Assuming Auto MDI-X Disabled)

| Device Group | Transmit (Tx) | Receive (Rx) |
| :--- | :---: | :---: |
| PCs / Servers / Routers | Pins `1, 2` | Pins `3, 6` |
| Switches | Pins `3, 6` | Pins `1, 2` |

- **Different groups** (PC/Server/Router ↔ Switch) → **Copper Straight-Through**
- **Same group** (Switch ↔ Switch, Router ↔ Router within `100 m`) → **Copper Cross-Over**

## Connection Matrix

| Link | Distance | Selected Cable | Rationale |
| :--- | :---: | :--- | :--- |
| `PC1` (`Fa0`) ↔ `Switch3` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `PC2` (`Fa0`) ↔ `Switch4` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `PC3` (`Fa0`) ↔ `Switch7` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `Server1` (`Fa0`) ↔ `Switch8` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `Switch3` ↔ `Switch1` | LAN | Copper Cross-Over | Same device type |
| `Switch1` ↔ `Switch2` | LAN | Copper Cross-Over | Same device type |
| `Switch4` ↔ `Switch2` | LAN | Copper Cross-Over | Same device type |
| `Switch7` ↔ `Switch5` | LAN | Copper Cross-Over | Same device type |
| `Switch5` ↔ `Switch6` | LAN | Copper Cross-Over | Same device type |
| `Switch8` ↔ `Switch6` | LAN | Copper Cross-Over | Same device type |
| `Switch1` ↔ `R2` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `Switch2` ↔ `R2` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `Switch5` ↔ `R4` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `Switch6` ↔ `R4` | LAN | Copper Straight-Through | Opposite Tx/Rx pinouts |
| `R1` ↔ `R2` | `50 m` | Copper Cross-Over | Same device type; within UTP `100 m` limit |
| `R1` ↔ `R3` | `3 km` | Fiber — Single-Mode (`S`) | Exceeds UTP (`100 m`) and MMF (`550 m`) limits |
| `R3` ↔ `R4` | `250 m` | Fiber — Multi-Mode (`M`) *(Theoretical)* / `S` *(PT 9.0.1)* | Exceeds UTP (`100 m`); fits MMF (`550 m`) — see PT 9.0.1 note below |

## Packet Tracer 9.0.1 Implementation Note
- **Split Fiber Cables:** Earlier Packet Tracer versions (e.g., `8.2` used in the course video) provided a single generic Fiber icon. Starting with `9.0.0+` (implemented here in `9.0.1`), fiber cables are split into **`S` (Single-Mode)** and **`M` (Multi-Mode)** and must match the installed SFP transceiver.
- **Cisco `2911` Hardware Module Requirement:** The `2911` router ships with copper RJ-45 ports only. To terminate fiber links, the router was powered off in the `Physical` tab and populated with **`HWIC-1GE-SFP`** + **`GLC-LH-SMD`** before powering back on.
- **`R3 ↔ R4` (`250 m`) Limitation:** Although **Multi-Mode Fiber (`M`)** is the theoretically optimal choice for `250 m`, the `GLC-LH-SMD` SFP module available for the `2911` in Packet Tracer accepts **Single-Mode (`S`)** only. Therefore, `S` was used in the `.pkt` file while preserving the `2911` router model. (Alternative models such as `ISR4321`/`ISR4331` support `GLC-GE-100FX` for Multi-Mode testing.)
- **Link Status:** Red interface triangles on routers are expected at this stage until IP addressing and `no shutdown` are configured in upcoming labs.

## Status
- [x] All PC, Server, Switch, and Router links connected per pinout and distance rules
- [x] Fiber SFP modules installed (`HWIC-1GE-SFP` + `GLC-LH-SMD`) on fiber-linked `2911` routers
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Connecting Devices | Day 2 Lab](http://www.youtube.com/watch?v=K6Qt23sY68Y)