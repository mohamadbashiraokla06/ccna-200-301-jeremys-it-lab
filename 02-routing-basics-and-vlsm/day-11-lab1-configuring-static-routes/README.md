# Day 11 Lab 1 — Configuring Static Routes

> **Scope:** Basic device configuration from scratch (`R1`, `R2`, `R3`, `PC1`, `PC2`) and two-way IPv4 static routing (`ip route`) across four `/24` subnets.

## Objective
Configure IPv4 interface addressing, descriptions, and default gateways on an unconfigured three-router topology, then add the required static routes (4 routes total) so `PC1` and `PC2` can communicate bidirectionally.

## Topology Screenshot
![Day 11 Lab 1 Topology](./topology.png)

```text
[PC1] --- [SW1] --- (G0/1) [R1] (G0/0) --- (G0/0) [R2] (G0/1) --- (G0/0) [R3] (G0/1) --- [SW2] --- [PC2]
   192.168.1.0/24                 192.168.12.0/24           192.168.13.0/24             192.168.3.0/24
```

## Addressing Table (`255.255.255.0` / `/24` for all subnets)

| Device | Interface | IPv4 Address | Default Gateway / Description |
| :--- | :--- | :--- | :--- |
| `PC1` | `Fa0` | `192.168.1.1` | GW: `192.168.1.254` |
| `R1` | `G0/1` | `192.168.1.254` | `to SW1` |
| `R1` | `G0/0` | `192.168.12.1` | `to R2` |
| `R2` | `G0/0` | `192.168.12.2` | `to R1` |
| `R2` | `G0/1` | `192.168.13.2` | `to R3` |
| `R3` | `G0/0` | `192.168.13.3` | `to R2` |
| `R3` | `G0/1` | `192.168.3.254` | `to SW2` |
| `PC2` | `Fa0` | `192.168.3.1` | GW: `192.168.3.254` |

## Static Routing Plan (4 Routes)

| Router | Remote Network | Next-Hop IP / Method |
| :--- | :--- | :--- |
| `R1` | `192.168.3.0/24` | `192.168.12.2` (`R2 G0/0`) |
| `R2` | `192.168.1.0/24` | `192.168.12.1` (`R1 G0/0`) *(preferred over exit-interface `G0/0`)* |
| `R2` | `192.168.3.0/24` | `192.168.13.3` (`R3 G0/0`) |
| `R3` | `192.168.1.0/24` | `192.168.13.2` (`R2 G0/1`) |

## Cisco IOS Configurations

### `R1`
```ios
enable
configure terminal
hostname R1

interface g0/1
 ip address 192.168.1.254 255.255.255.0
 description to SW1
 no shutdown

interface g0/0
 ip address 192.168.12.1 255.255.255.0
 description to R2
 no shutdown

exit
ip route 192.168.3.0 255.255.255.0 192.168.12.2

end
write memory
```

### `R2`
```ios
enable
configure terminal
hostname R2

interface g0/0
 ip address 192.168.12.2 255.255.255.0
 description to R1
 no shutdown

interface g0/1
 ip address 192.168.13.2 255.255.255.0
 description to R3
 no shutdown

exit
ip route 192.168.1.0 255.255.255.0 192.168.12.1
ip route 192.168.3.0 255.255.255.0 192.168.13.3

end
write memory
```

### `R3`
```ios
enable
configure terminal
hostname R3

interface g0/0
 ip address 192.168.13.3 255.255.255.0
 description to R2
 no shutdown

interface g0/1
 ip address 192.168.3.254 255.255.255.0
 description to SW2
 no shutdown

exit
ip route 192.168.1.0 255.255.255.0 192.168.13.2

end
write memory
```

## Verification Commands

```ios
show ip interface brief
show ip route
show running-config | include ip route
```

```text
! On PC1 & PC2 (Command Prompt)
ipconfig
ping 192.168.3.1    ! From PC1 -> PC2
```

- **Expected Routing Table:** Connected (`C`), Local (`/32` `L`), and Static (`S [1/0] via <next-hop>`) entries present for all four subnets across `R1`, `R2`, and `R3`.
- **Switch Note:** No switch configuration was required for this lab.

## Troubleshooting Notes

### 1. Ping Failed Between `PC1` and `PC2` — Typo in `PC1` Default Gateway
- **Symptom:** `ping 192.168.3.1` from `PC1` failed even though all router interfaces were `up / up`, static routes were valid across `R1`–`R3`, and `PC2` was properly configured.
- **Root Cause:** Running `ipconfig` on `PC1` revealed a transposed-digit typo in its **Default Gateway**: **`192.186.1.254`** (`186` instead of `168`). Because the gateway was outside `PC1`'s subnet and did not exist, `PC1` could not forward off-subnet traffic to `R1`.
- **Fix:** Updated `PC1`'s Default Gateway (`Config > Settings` or `Desktop > IP Configuration`) to **`192.168.1.254`**, then re-tested `ping 192.168.3.1`.
- **Status:** Resolved ✅

### 2. Exit-Interface Static Route on Ethernet (`R2` → `192.168.1.0/24`)
- **Observation:** Following the video's practice of using an exit interface (`ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0`) caused `R2`'s routing table to display `192.168.1.0/24 is directly connected, GigabitEthernet0/0`.
- **Best Practice / Refinement:** On Ethernet links, an exit-interface-only static route triggers ARP requests for the destination host IP and relies on **Proxy ARP** on the neighbor router (`R1`). Remove the old route explicitly before adding the next-hop IP (since adding a second `ip route` does not overwrite the first):
  ```ios
  no ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0
  ip route 192.168.1.0 255.255.255.0 192.168.12.1
  ```

## Status
- [x] Configured hostnames, interfaces, and descriptions on `R1`, `R2`, and `R3`
- [x] Added bidirectional static routes across all three routers (4 routes total)
- [x] Diagnosed and fixed `PC1` Default Gateway typo (`192.186.1.254` → `192.168.1.254`)
- [x] Documented exit-interface vs next-hop behavior on `R2`
- [x] Verified end-to-end `ping` between `PC1` and `PC2`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Configuring Static Routes | Day 11 Lab 1](http://www.youtube.com/watch?v=XHxOtIav2k8)