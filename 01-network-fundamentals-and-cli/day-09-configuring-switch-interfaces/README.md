# Day 9 Lab — Configuring Switch & Router Interfaces

> **Scope:** Manual configuration of hostnames, IPv4 addressing, `speed`/`duplex`, interface descriptions, disabling unused ports, and saving running configurations across `R1`, `SW1`, and `SW2`. *(Topology built from scratch in Cisco Packet Tracer `9.0.1` as the pre-built Day 9 file was absent from the course archive.)*

## Objective
Configure a single Class B LAN (`172.16.0.0/16`) across a router (`R1`), two switches (`SW1`, `SW2`), and four end hosts (`PC1`–`PC4`), applying explicit `speed 1000` and `duplex full` on inter-device links, documenting all interfaces, shutting down unused switch ports, and testing all three IOS configuration-saving commands.

## Topology Screenshot
![Day 9 Topology](./topology.png)

## Device & Cabling Overview

| Local Side | Remote Side | Cable Type | Link Purpose |
| :--- | :--- | :--- | :--- |
| `R1` (`G0/0`) | `SW1` (`G0/1`) | Copper Straight-Through | Router to Switch uplink |
| `SW1` (`G0/2`) | `SW2` (`G0/1`) | Copper Cross-Over | Switch to Switch trunk/link |
| `SW1` (`Fa0/1`) | `PC1` (`Fa0`) | Copper Straight-Through | End host |
| `SW1` (`Fa0/2`) | `PC2` (`Fa0`) | Copper Straight-Through | End host |
| `SW2` (`Fa0/1`) | `PC3` (`Fa0`) | Copper Straight-Through | End host |
| `SW2` (`Fa0/2`) | `PC4` (`Fa0`) | Copper Straight-Through | End host |

## Addressing Table (`172.16.0.0/16`)

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| `R1` | `G0/0` | `172.16.255.254` | `255.255.0.0` | — |
| `PC1` | `Fa0` | `172.16.0.1` | `255.255.0.0` | `172.16.255.254` |
| `PC2` | `Fa0` | `172.16.0.2` | `255.255.0.0` | `172.16.255.254` |
| `PC3` | `Fa0` | `172.16.0.3` | `255.255.0.0` | `172.16.255.254` |
| `PC4` | `Fa0` | `172.16.0.4` | `255.255.0.0` | `172.16.255.254` |

## Cisco IOS Configurations

### `R1` (`2911`)
```ios
enable
configure terminal
hostname R1

interface g0/0
 ip address 172.16.255.254 255.255.0.0
 speed 1000
 duplex full
 description to SW1
 no shutdown

! Unused router interfaces remain shutdown by default
interface range g0/1 - 2
 description not in use

end
show ip interface brief
copy running-config startup-config
show startup-config
```

### `SW1` (`2960-24TT`)
```ios
enable
configure terminal
hostname SW1

interface g0/1
 speed 1000
 duplex full
 description to R1

interface g0/2
 speed 1000
 duplex full
 description to SW2

interface range f0/1 - 2
 description to end hosts

interface range f0/3 - 24
 description not in use
 shutdown

end
show interfaces status
write memory
show startup-config
```

### `SW2` (`2960-24TT`)
```ios
enable
configure terminal
hostname SW2

interface g0/1
 speed 1000
 duplex full
 description to SW1

interface range f0/1 - 2
 description to end hosts

interface range g0/2, f0/3 - 24
 description not in use
 shutdown

end
show interfaces status
write
show startup-config
```

## Verification & Packet Tracer Notes
- **Command Scope Difference:** `show interfaces status` works on Cisco **switches** (`SW1`, `SW2`), while Cisco **routers** (`R1`) use `show ip interface brief`.
- **Temporary Link-Down During Setup:** Manually setting `speed 1000` and `duplex full` on only one end (e.g., `R1 G0/0` or `SW1 G0/2`) temporarily shows the link as `up / down` or `notconnect` in Packet Tracer until the matching side is also configured.
- **`a-1000` / `a-full` Display Quirk:** Packet Tracer displays `a-1000` and `a-full` (indicating auto-negotiation) in `show interfaces status` even after manual configuration; on real Cisco hardware these appear as `1000` and `full` without the `a-` prefix.
- **Saving Methods Practiced:** `copy running-config startup-config` (`R1`), `write memory` (`SW1`), and `write` (`SW2`) — all persist `running-config` to `startup-config`.
- **Connectivity Check:** Verify `ping 172.16.255.254` and `ping 172.16.0.4` from `PC1` after all interfaces are up.

## Status
- [x] Built Day 9 topology and configured PC default gateways manually
- [x] Configured hostnames, descriptions, and IPv4 addressing on `R1` and `PC1`–`PC4`
- [x] Set manual `speed 1000` and `duplex full` on inter-device links
- [x] Disabled unused switch ports (`SW1: Fa0/3–24`, `SW2: G0/2, Fa0/3–24`)
- [x] Saved configurations using all three IOS commands and verified `startup-config`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Configuring Interfaces | Day 9 Lab](http://www.youtube.com/watch?v=rzDb5DoBKRk)