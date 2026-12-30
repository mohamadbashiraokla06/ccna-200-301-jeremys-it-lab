# Day 12 Lab — Life of a Packet

> **Scope:** Traffic analysis and Layer 2/Layer 3 header tracking lab using Cisco Packet Tracer **Simulation Mode** (no CLI configuration tasks required — pre-configured lab topology from Jeremy's IT Lab).

## Objective
Trace how **Source/Destination MAC addresses** change at every Layer 3 hop while **Source/Destination IPv4 addresses** remain constant end-to-end, contrast remote-network vs. local-LAN forwarding, and practice locating MAC addresses and inspecting `In Layers` vs. `Out Layers` in Simulation Mode.

## Topology Screenshot
![Day 12 Topology](./topology.png)

```text
                       192.168.1.0/24           R1-R2           R2-R3           192.168.3.0/24
[PC1] (Fa0) --- (F0/1) [SW1] (G0/1) --- (G0/0) [R1] (G0/1) --- (G0/0) [R2] (G0/1) --- (G0/0) [R3] (G0/1) --- (G0/1) [SW2] --- [PC4]
                (F0/3)
                  |
                [PC3]
```

## Device & MAC Address Reference

> **Note:** Router MAC addresses in this lab were manually overridden with the `mac-address` interface command so their last 4 hex digits are easy to track during inspection. `BIA` (*Burnt-In Address*) shows the original factory address next to the active address.

| Device | Interface | Role / Subnet | Last 4 Hex Digits of Active MAC | Lookup Command |
| :--- | :--- | :--- | :---: | :--- |
| `PC1` | `Fa0` | Host (`192.168.1.1/24`) | `1111` | `ipconfig /all` |
| `PC3` | `Fa0` | Host (`192.168.1.3/24`) | `3333` | `ipconfig /all` |
| `PC4` | `Fa0` | Host (`192.168.3.0/24`) | `4444` | `ipconfig /all` |
| `R1` | `G0/0` | Default GW for `192.168.1.0/24` | `AAAA` | `show interface g0/0` |
| `R1` | `G0/1` | Link to `R2` | `BBBB` | `show interface g0/1` |
| `R2` | `G0/0` | Link to `R1` | `CCCC` | `show interface g0/0` |
| `R2` | `G0/1` | Link to `R3` | `DDDD` | `show interface g0/1` |
| `R3` | `G0/0` | Link to `R2` | `EEEE` | `show interface g0/0` |
| `R3` | `G0/1` | Default GW for `192.168.3.0/24` | `FFFF` | `show interface g0/1` |

*(Layer 2 switches `SW1` and `SW2` do not rewrite Ethernet Source/Destination MAC addresses when forwarding frames.)*

---

## Lab Questions & Verification Answers

### Question 1 — `PC1` Pings `PC4` (Remote Network)
* **Constant L3 Header (End-to-End):** `Source IP = PC1 (192.168.1.1)` | `Destination IP = PC4 (192.168.3.0/24)`

| Segment | Link | Source MAC | Destination MAC | Why |
| :---: | :--- | :--- | :--- | :--- |
| **a** | `PC1` → `SW1` | `PC1` (`...1111`) | `R1 G0/0` (`...AAAA`) | Remote destination; `PC1` targets its Default Gateway |
| **b** | `SW1` → `R1` | `PC1` (`...1111`) | `R1 G0/0` (`...AAAA`) | `SW1` forwards at Layer 2 without changing MACs |
| **c** | `R1` → `R2` | `R1 G0/1` (`...BBBB`) | `R2 G0/0` (`...CCCC`) | `R1` decapsulates and re-encapsulates toward next hop `R2` |
| **d** | `R2` → `R3` | `R2 G0/1` (`...DDDD`) | `R3 G0/0` (`...EEEE`) | `R2` decapsulates and re-encapsulates toward next hop `R3` |
| **e** | `R3` → `SW2` | `R3 G0/1` (`...FFFF`) | `PC4` (`...4444`) | `192.168.3.0/24` is directly connected; `R3` targets `PC4` |
| **f** | `SW2` → `PC4` | `R3 G0/1` (`...FFFF`) | `PC4` (`...4444`) | `SW2` forwards at Layer 2 without changing MACs |

### Question 2 — `PC1` Pings `PC3` (Same Local Subnet)
* **Constant L3 Header (End-to-End):** `Source IP = PC1 (192.168.1.1)` | `Destination IP = PC3 (192.168.1.3)`

| Segment | Link | Source MAC | Destination MAC | Why |
| :---: | :--- | :--- | :--- | :--- |
| **a** | `PC1` → `SW1` | `PC1` (`...1111`) | `PC3` (`...3333`) | Same subnet; Default Gateway (`R1`) is bypassed |
| **b** | `SW1` → `PC3` | `PC1` (`...1111`) | `PC3` (`...3333`) | `SW1` forwards out `F0/3` without altering MACs |

### Question 3 — Return Path: `PC4` → `PC1` (Reverse of Question 1)
* **Constant L3 Header (End-to-End):** `Source IP = PC4 (192.168.3.0/24)` | `Destination IP = PC1 (192.168.1.1)`

| Segment | Link | Source MAC | Destination MAC |
| :---: | :--- | :--- | :--- |
| **a** | `PC4` → `SW2` | `PC4` (`...4444`) | `R3 G0/1` (`...FFFF`) |
| **b** | `SW2` → `R3` | `PC4` (`...4444`) | `R3 G0/1` (`...FFFF`) |
| **c** | `R3` → `R2` | `R3 G0/0` (`...EEEE`) | `R2 G0/1` (`...DDDD`) |
| **d** | `R2` → `R1` | `R2 G0/0` (`...CCCC`) | `R1 G0/1` (`...BBBB`) |
| **e** | `R1` → `SW1` | `R1 G0/0` (`...AAAA`) | `PC1` (`...1111`) |
| **f** | `SW1` → `PC1` | `R1 G0/0` (`...AAAA`) | `PC1` (`...1111`) |

---

## Commands Used & Simulation Workflow

```text
! On PC1, PC3, PC4 (Command Prompt)
ipconfig /all             ! Check Physical Address (MAC) under FastEthernet0
ping <PC4_IP>             ! Run in Realtime Mode first to complete ARP & MAC learning
ping 192.168.1.3          ! Run in Realtime Mode before tracing Question 2
```

```ios
! On R1, R2, R3 (Privileged EXEC)
enable
show interface g0/0       ! Compare active MAC address vs. BIA (Burnt-In Address)
show interface g0/1
show running-config       ! Shows the manual mac-address override configured per interface
```

- **Simulation Tip:** Send an initial `ping` in **Realtime Mode** so ARP and switch MAC learning finish (initial timeouts are normal), then switch to **Simulation Mode**, resend the `ping`, and compare **`In Layers`** vs. **`Out Layers`** at each device.

## Key Takeaways
- **IPv4 addresses stay constant** from original source to final destination across routed hops (without NAT).
- **MAC addresses change per segment** at every Layer 3 boundary (router interface); each router strips the old Ethernet header/trailer and builds a new one for the next hop.
- **Layer 2 switches never rewrite MACs** — they only learn the source MAC and forward the frame out the egress port.
- **Same-subnet traffic skips the Default Gateway** and sends directly to the destination host's MAC address.
- **Active MAC vs. `BIA`:** An interface can operate with a manually configured `mac-address` while still displaying its factory-burned `BIA` in `show interface`.

## Status
- [x] Verified MAC addresses using `ipconfig /all` (PCs) and `show interface` (routers)
- [x] Completed Question 1 (`PC1` → `PC4` remote path) and verified in Simulation Mode
- [x] Completed Question 2 (`PC1` → `PC3` local path) and verified in Simulation Mode
- [x] Documented Question 3 (`PC4` → `PC1` reverse path)
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Life of a Packet | Day 12 Lab](http://www.youtube.com/watch?v=bfsEqDeHbpI)