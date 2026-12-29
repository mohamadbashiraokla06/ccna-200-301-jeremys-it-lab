# Day 1 Lab — Intro to Packet Tracer

> **Scope:** Topology-only lab (no CLI configurations or IP addressing yet; cable selection is introduced in Day 2).

## Objective
Familiarize with the Cisco Packet Tracer interface and recreate the dual-branch network diagram from the Day 1 lecture (`New York` branch, `Tokyo` branch, `The Internet` router, and an external `Attacker` laptop).

## Topology Screenshot
![Day 1 Topology](./topology.png)

## Device Inventory

| Role / Branch | Device Name | Model / Type |
| :--- | :--- | :--- |
| Internet (pre-placed) | `The Internet` | Cisco ISR `2911` Router |
| New York Branch | `PC1`, `PC2` | Generic PC |
| New York Branch | `Switch1` | Cisco Catalyst `2960` |
| New York Branch | `R1` | Cisco ISR `2911` Router |
| New York Branch | `Firewall1` | Cisco ASA `5505` |
| Tokyo Branch | `R2` | Cisco ISR `2911` Router |
| Tokyo Branch | `Firewall2` | Cisco ASA `5505` |
| Tokyo Branch | `Switch2` | Cisco Catalyst `2960` |
| Tokyo Branch | `Server1`, `Server2` | Generic Server |
| External | `Attacker` | Generic Laptop |

## Connections (Auto-Selected Cable Type)
- `PC1`, `PC2` ↔ `Switch1` ↔ `R1` ↔ `Firewall1` ↔ `The Internet`
- `The Internet` ↔ `R2` ↔ `Firewall2` ↔ `Switch2` ↔ `Server1`, `Server2`
- `Attacker` ↔ `The Internet`

## Design Note
- **Firewall Placement:** In New York, `Firewall1` sits **outside** the router (`R1` ↔ `Firewall1` ↔ `The Internet`). In Tokyo, `Firewall2` sits **inside** the router (`The Internet` ↔ `R2` ↔ `Firewall2` ↔ `Switch2`). Both placements are valid depending on the network design.
- **No Active CLI Config:** Link lights remain unconfigured by design until device configuration topics begin in subsequent days.

## Status
- [x] Packet Tracer workspace configured (`Options > Preferences` labels & fonts)
- [x] Devices placed, renamed, and linked
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Packet Tracer Introduction | Day 1 Lab](http://www.youtube.com/watch?v=a1Im6GYaSno)