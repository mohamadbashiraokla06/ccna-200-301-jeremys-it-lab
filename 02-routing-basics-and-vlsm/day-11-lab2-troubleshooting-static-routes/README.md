# Day 11 Lab 2 — Troubleshooting Static Routes

> **Scope:** Systematic troubleshooting of a pre-configured three-router topology with **one intentional misconfiguration per router** (`R1`, `R2`, `R3`) blocking `PC1` ↔ `PC2` connectivity.

## Objective
Diagnose the end-to-end failure starting from `PC1`, inspect interfaces and routing tables hop-by-hop across `R1`, `R2`, and `R3`, remove or overwrite the three misconfigurations properly, and confirm bidirectional `ping` between `PC1` and `PC2`.

## Topology Screenshot
![Day 11 Lab 2 Topology](./topology.png)

```text
[PC1] --- [SW1] --- (G0/1) [R1] (G0/0) --- (G0/0) [R2] (G0/1) --- (G0/0) [R3] (G0/1) --- [SW2] --- [PC2]
   192.168.1.0/24                 192.168.12.0/24           192.168.13.0/24             192.168.3.0/24
```

## Faults Found & Fixes Summary

| Device | Verification Command | Misconfiguration Found | Root Cause / IOS Behavior | Fix Applied |
| :--- | :--- | :--- | :--- | :--- |
| **`R1`** | `show ip route`<br>`show running-config \| include ip route` | Static route to `192.168.3.0/24` pointed to **`192.168.12.3`** | Wrong next-hop IP (should be `R2 G0/0`: `192.168.12.2`) | Removed old route with `no ip route ...` and added next-hop `192.168.12.2` |
| **`R2`** | `show ip route`<br>`show running-config \| include ip route` | Static route to `192.168.3.0/24` used exit interface **`GigabitEthernet0/0`** | Wrong exit interface (points to `R1` instead of `R3`). Adding the right route without removing the wrong one keeps **both** and triggers **load balancing** | Removed old route (`g0/0`) and configured `g0/1` *(see next-hop note below)* |
| **`R3`** | `show ip interface brief` | `G0/0` had IP **`192.168.23.3`** | Wrong subnet/octet (should be `192.168.13.3` on the `R2 ↔ R3` link). Entering a new `ip address` **automatically overwrites** the old one | Configured `ip address 192.168.13.3 255.255.255.0` on `g0/0` |

## Diagnostic & Repair Commands

### Step 1 — Verify Host & Default Gateway (`PC1`)
```text
ping 192.168.3.1          ! Confirm failure
ipconfig                  ! Check IP, mask, and Default Gateway
ipconfig /all             ! View full details including MAC (Physical Address)
ping 192.168.1.254        ! Confirm reachability to R1 Default Gateway
```

### Step 2 — Fix `R1` (Wrong Next-Hop IP)
```ios
show ip interface brief
show ip route
show running-config | include ip route

configure terminal
 no ip route 192.168.3.0 255.255.255.0 192.168.12.3
 ip route 192.168.3.0 255.255.255.0 192.168.12.2
end
write memory
```

### Step 3 — Fix `R2` (Wrong Exit Interface)
```ios
show ip interface brief
show ip route
show running-config | include ip route

configure terminal
 no ip route 192.168.3.0 255.255.255.0 g0/0
 ip route 192.168.3.0 255.255.255.0 g0/1
end
write memory
```

> **Best-Practice Note:** The video walkthrough fixes `R2` using exit interface `g0/1`. On Ethernet links in production, specifying the **next-hop IP** (`192.168.13.3`) is generally preferred over an exit-interface-only route to avoid relying on **Proxy ARP**.

### Step 4 — Fix `R3` (Wrong Interface IP Address)
```ios
show ip interface brief

configure terminal
 interface g0/0
  ip address 192.168.13.3 255.255.255.0
end
! Confirm existing static route to 192.168.1.0/24 via 192.168.13.2
show ip route
write memory
```

### Step 5 — Final Connectivity Verification (`PC1`)
```text
ping 192.168.3.1
```

*(The first packet or two may time out due to ARP resolution; subsequent replies succeed.)*

## Key IOS Takeaways & CLI Shortcuts
- **Pipe filtering:** `show running-config | include ip route` isolates static route lines quickly.
- **Line jump:** Use `Ctrl + A` to move to the start of a pasted command and prepend `no ` to delete it.
- **Routes vs. Interface IPs:** Static routes are **additive** (new routes do not overwrite old ones, causing unintended load balancing unless deleted with `no ip route`), whereas **`ip address`** on an interface **overwrites** the previous address directly.

## Interactive Simulator (Optional)
- Offline simulator: [day-11-lab2-simulator.html](./day-11-lab2-simulator.html)

## Status
- [x] Verified initial ping failure, `ipconfig /all`, and gateway connectivity on `PC1`
- [x] Fixed wrong next-hop static route on `R1` (`192.168.12.3` → `192.168.12.2`)
- [x] Removed wrong exit-interface route on `R2` (`g0/0` → `g0/1`) and noted load-balancing pitfall
- [x] Overwrote wrong `G0/0` IP on `R3` (`192.168.23.3` → `192.168.13.3`)
- [x] Verified end-to-end `ping` between `PC1` and `PC2`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Troubleshooting Static Routes | Day 11 Lab 2](http://www.youtube.com/watch?v=3z8YGEVFTiA)