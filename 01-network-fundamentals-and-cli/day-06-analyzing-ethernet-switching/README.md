# Day 6 Lab — Analyzing Ethernet Switching

> **Scope:** Layer 2 Ethernet switching, **ARP** resolution, and **MAC address table** analysis in Packet Tracer Simulation Mode.

## Objective
Predict and observe the exact sequence of **ARP** and **ICMP** messages sent when `PC1` pings `PC3` with empty ARP and MAC tables, identify PC MAC addresses using `show mac address-table`, and clear dynamic MAC entries.

## Topology Screenshot
![Day 6 Topology](./topology.png)

## Topology Overview (`192.168.1.0/24`)

| Switch | Interface | Connected Device / Link |
| :--- | :--- | :--- |
| `Switch1` | `Fa0/1` | `PC1` |
| `Switch1` | `Fa0/2` | `PC2` |
| `Switch1` | `G0/1` | Trunk/uplink to `Switch2` |
| `Switch2` | `Fa0/1` | `PC3` (`192.168.1.3`) |
| `Switch2` | `Fa0/2` | `PC4` |

## Message Sequence (`PC1` Pings `PC3` — Empty Tables)
1. **ARP Request (Broadcast):** `PC1` buffers the `ICMP` packet and broadcasts an ARP Request (Ethernet Type `0x0806`, destination MAC `FFFF.FFFF.FFFF`). Received by `PC2`, `PC3`, and `PC4`; ignored by `PC2` and `PC4`.
2. **ARP Reply (Unicast):** `PC3` replies directly to `PC1` via `Switch2` and `Switch1`.
3. **ICMP Echo Request (Unicast):** `PC1` sends the buffered ping directly to `PC3`.
4. **ICMP Echo Reply (Unicast):** `PC3` replies directly to `PC1` *(4 pings total by default on Packet Tracer PCs, vs 5 on Cisco IOS devices)*.

## Commands Used

```text
! On PC1 (Command Prompt)
arp -a
arp -d
ping 192.168.1.3

! Generate traffic for MAC learning (Realtime Mode)
! Ping PC1 -> PC2, and PC2 -> PC4
```

```ios
! On Switch1 and Switch2 (Privileged EXEC)
enable
show mac address-table
clear mac address-table dynamic
```

> **Packet Tracer Limitation:** Unlike GNS3 or real Cisco IOS, Packet Tracer does not support clearing a single MAC address or interface with `clear mac address-table dynamic` — only clearing all dynamic entries is available.

## Troubleshooting Note — Missing `ARP` in Simulation Mode
- **Issue:** `ARP` did not appear when running `ping 192.168.1.3`.
- **Checks / Fix:** Confirmed **Simulation Mode** was active, clicked **Reset Simulation**, enabled **`ARP`** and **`ICMP`** in **Edit Filters**, ran `arp -d` on `PC1` (and `clear mac address-table dynamic` on switches when needed), then stepped forward with **Capture / Forward** while checking the **`Event List`** (since stacked `ARP`/`ICMP` icons can hide each other). **Status: Resolved.**

## Status
- [x] Predicted and verified ARP Request, ARP Reply, and ICMP unicast flow in Simulation Mode
- [x] Inspected `show mac address-table` on `Switch1` and `Switch2`
- [x] Cleared dynamic MAC entries with `clear mac address-table dynamic`
- [x] Documented ARP visibility troubleshooting note
- [x] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Analyzing Ethernet Switching | Day 6 Lab](http://www.youtube.com/watch?v=Ig0dSaOQDI8)