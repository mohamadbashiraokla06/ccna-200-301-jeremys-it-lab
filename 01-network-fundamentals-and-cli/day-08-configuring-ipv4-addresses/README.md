# Day 8 Lab — Configuring IPv4 Addresses

> **Scope:** Hands-on IPv4 interface addressing on a Cisco router (`R1`), interface descriptions, enabling Layer 1/2 links with `no shutdown`, PC addressing across Class A/B/C networks, and inter-network `ping` verification.

## Objective
Configure IPv4 addresses and descriptions on `R1`'s three GigabitEthernet interfaces, bring them to `up / up`, assign matching addresses to `PC1`, `PC2`, and `PC3`, and verify end-to-end connectivity across all three subnets.

## Topology Screenshot
![Day 8 Topology](./topology.png)

## Addressing Table

| Subnet (Class) | Device | Interface | IPv4 Address | Subnet Mask | Default Gateway / Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `15.0.0.0/8` (Class A) | `R1` | `G0/0` | `15.255.255.254` | `255.0.0.0` | `## to Switch 1 ##` |
| `15.0.0.0/8` (Class A) | `PC1` | `Fa0` | `15.0.0.1` | `255.0.0.0` | GW: `15.255.255.254` *(pre-configured)* |
| `182.98.0.0/16` (Class B) | `R1` | `G0/1` | `182.98.255.254` | `255.255.0.0` | `## to Switch 2 ##` |
| `182.98.0.0/16` (Class B) | `PC2` | `Fa0` | `182.98.0.1` | `255.255.0.0` | GW: `182.98.255.254` *(pre-configured)* |
| `201.191.20.0/24` (Class C) | `R1` | `G0/2` | `201.191.20.254` | `255.255.255.0` | `## to Switch 3 ##` |
| `201.191.20.0/24` (Class C) | `PC3` | `Fa0` | `201.191.20.1` | `255.255.255.0` | GW: `201.191.20.254` *(pre-configured)* |

## Cisco IOS Configuration (`R1`)

```ios
enable
configure terminal

! Step 1: Set hostname
hostname R1

! Step 2: Check initial interface states from Global Config
do show ip interface brief

! Step 3: Configure interfaces, descriptions, and enable links
interface GigabitEthernet 0/0
 ip address 15.255.255.254 255.0.0.0
 description ## to Switch 1 ##
 no shutdown

interface GigabitEthernet 0/1
 ip address 182.98.255.254 255.255.0.0
 description ## to Switch 2 ##
 no shutdown

interface GigabitEthernet 0/2
 ip address 201.191.20.254 255.255.255.0
 description ## to Switch 3 ##
 no shutdown

! Steps 4-5: Verify and save configuration
end
show ip interface brief
show running-config
write memory
! Alternatives: wr  |  copy running-config startup-config
```

## Verification & Connectivity Tests

```text
! From PC1 > Desktop > Command Prompt (Step 7)
ping 182.98.0.1      ! PC1 -> PC2 (Class A to Class B)
ping 201.191.20.1    ! PC1 -> PC3 (Class A to Class C)
```

- **Expected `show ip interface brief`:** `G0/0`, `G0/1`, and `G0/2` show `YES manual up up` (Layer 1 `Status` and Layer 2 `Protocol` both active).
- **Running Config Notes:** `duplex auto` and `speed auto` appear by default on router interfaces, and `Vlan1` remains `shutdown`.
- **CLI Tip:** Use `Ctrl + A` to jump to the start of a line and prepend `do` when running `show` commands from Global Configuration mode.

## Troubleshooting Note — `administratively down / down`
- **Issue:** `G0/0` showed `15.255.255.254 YES manual administratively down down` after assigning the IPv4 address.
- **Root Cause:** Cisco router interfaces are shut down administratively by default.
- **Fix:** Enter `interface GigabitEthernet 0/0`, run `no shutdown`, and re-check with `show ip interface brief` (and verify the subnet mask using `show running-config interface g0/0`, since `show ip interface brief` omits masks). **Status: Resolved.**

## Status
- [x] Configured hostname `R1`
- [x] Assigned IPv4 addresses, subnet masks, and descriptions on `G0/0`, `G0/1`, and `G0/2`
- [x] Enabled all three interfaces (`no shutdown`) and verified `up / up`
- [x] Saved running configuration to `startup-config`
- [x] Configured IPv4 addresses on `PC1`, `PC2`, and `PC3`
- [x] Verified cross-subnet reachability from `PC1` via `ping`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Configuring IP Addresses | Day 8 Lab](http://www.youtube.com/watch?v=e1jbvyMeS5I)