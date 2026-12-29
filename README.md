# CCNA 200-301 (v1.1) Hands-On Labs — Jeremy's IT Lab

![Cisco CCNA](https://img.shields.io/badge/Cisco-CCNA%20200--301%20v1.1-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-9.0.1-005073?style=flat-square)
![Progress](https://img.shields.io/badge/Course%20Labs-0%2F51%20Completed-lightgrey?style=flat-square)
![Mega Lab](https://img.shields.io/badge/Mega%20Lab-0%2F9%20Parts-lightgrey?style=flat-square)

A structured portfolio documenting my hands-on implementation of all **51 practical labs** and the **CCNA Mega Lab (9 parts)** from **Jeremy's IT Lab — Free CCNA v1.1 200-301 Complete Course**.

Each lab folder holds the Packet Tracer topology (`.pkt` / `.pka`), CLI notes, verification outputs, and troubleshooting logs where relevant. Raw packet captures (`.pcap`/`.pcapng`) and virtual machine images are excluded via `.gitignore` to keep the repository lightweight and free of sensitive data.

---

## Course & Official Resources

| Resource | Link |
| :--- | :--- |
| YouTube Channel | [Jeremy's IT Lab (@JeremysITLab)](https://www.youtube.com/@JeremysITLab) |
| Full Course Playlist | [Free CCNA v1.1 200-301 Complete Course](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| JITL Academy Course Portal | [CCNA 200-301 Full Course](https://courses.jeremysitlab.com/p/ccna) |
| Official Website | [jeremysitlab.com](https://www.jeremysitlab.com) |
| CCNA Mega Lab Walkthrough | [Complete Network Configuration // CCNA Mega Lab](https://www.youtube.com/watch?v=2p7-MluKAgE) |
| CCNA Mega Lab Files | [jitl.jp/mega-lab](https://jitl.jp/mega-lab) |
| Cisco Exam Topics (v1.1) | [200-301 CCNA Exam Topics](https://learningnetwork.cisco.com/s/ccna-exam-topics) · [v1.1 Official PDF](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301-CCNA-v1.1.pdf) |

> **Exam Timeline Note:** Per Cisco's official exam topics page, the last date to test for **CCNA 200-301 v1.1** is **February 2, 2027**, and **v2.0** begins on **February 3, 2027**.

---

## Lab Environment & Tools

- **Network Simulation:** Cisco Packet Tracer `9.0.1` (48 `.pkt` labs + `.pka` Mega Lab)
- **Traffic Analysis:** Wireshark (Day 30 TCP/UDP capture analysis)
- **Security & Virtualization:** Kali Linux (Day 48) and Oracle VirtualBox (Day 54)
- **Host OS:** Windows

---

## Overall Progress

| Module | Topic | Labs | Completed |
| :--- | :--- | :---: | :---: |
| [01](#01--network-fundamentals--cli) | Network Fundamentals & CLI | 7 | `0 / 7` |
| [02](#02--routing-basics--vlsm) | Routing Basics & VLSM | 4 | `0 / 4` |
| [03](#03--layer-2-switching--redundancy) | Layer 2 Switching & Redundancy | 8 | `0 / 8` |
| [04](#04--dynamic-routing--fhrp) | Dynamic Routing & FHRP | 6 | `0 / 6` |
| [05](#05--ipv6--traffic-analysis) | IPv6 & Traffic Analysis | 4 | `0 / 4` |
| [06](#06--acls--ip-services) | ACLs & IP Services | 14 | `0 / 14` |
| [07](#07--network-security--architectures) | Network Security & Architectures | 7 | `0 / 7` |
| [08](#08--wireless-lan-wlc) | Wireless LAN (WLC) | 1 | `0 / 1` |
| **Subtotal** | **Course Labs** | **51** | **`0 / 51`** |
| [09](#09--capstone-ccna-mega-lab) | CCNA Mega Lab (Capstone) | 9 Parts | `0 / 9` |

---

## Repository Structure

```text
ccna-200-301-jeremys-it-lab/
├── 01-network-fundamentals-and-cli/
│   ├── day-01-intro-to-packet-tracer/
│   ├── day-02-connecting-devices/
│   ├── day-03-osi-model-tcp-ip/
│   ├── day-04-basic-device-security-cli/
│   ├── day-06-analyzing-ethernet-switching/
│   ├── day-08-configuring-ipv4-addresses/
│   └── day-09-configuring-switch-interfaces/
├── 02-routing-basics-and-vlsm/
│   ├── day-11-lab1-configuring-static-routes/
│   ├── day-11-lab2-troubleshooting-static-routes/
│   ├── day-12-life-of-a-packet/
│   └── day-15-subnetting-vlsm/
├── 03-layer2-switching-and-redundancy/
│   ├── day-16-vlans-part-1/
│   ├── day-17-vlans-part-2/
│   ├── day-18-multilayer-switching-vlans-part-3/
│   ├── day-19-dtp-vtp/
│   ├── day-20-analyzing-stp/
│   ├── day-21-configuring-stp/
│   ├── day-22-rapid-stp-rstp/
│   └── day-23-etherchannel/
├── 04-dynamic-routing-and-fhrp/
│   ├── day-24-floating-static-routes/
│   ├── day-25-configuring-eigrp/
│   ├── day-26-configuring-ospf-part-1/
│   ├── day-27-configuring-ospf-part-2/
│   ├── day-28-configuring-ospf-part-3/
│   └── day-29-configuring-hsrp/
├── 05-ipv6-and-traffic-analysis/
│   ├── day-30-wireshark-demo-tcp-udp/
│   ├── day-31-configuring-ipv6-part-1/
│   ├── day-32-configuring-ipv6-part-2/
│   └── day-33-configuring-ipv6-part-3/
├── 06-acls-and-ip-services/
│   ├── day-34-standard-acls/
│   ├── day-35-extended-acls/
│   ├── day-36-cdp-lldp/
│   ├── day-37-ntp/
│   ├── day-38-dns/
│   ├── day-39-dhcp/
│   ├── day-40-snmp/
│   ├── day-41-syslog/
│   ├── day-42-ssh/
│   ├── day-43-ftp-tftp/
│   ├── day-44-static-nat/
│   ├── day-45-dynamic-nat/
│   ├── day-46-voice-vlans-qos-part-1/
│   └── day-47-qos-part-2/
├── 07-network-security-and-architectures/
│   ├── day-48-kali-linux-demo-security/
│   ├── day-49-port-security/
│   ├── day-50-dhcp-snooping/
│   ├── day-51-dynamic-arp-inspection-dai/
│   ├── day-52-stp-fhrp-synchronization/
│   ├── day-53-gre-tunnels/
│   └── day-54-oracle-virtualbox-cloud/
├── 08-wireless-lan-wlc/
│   └── day-58-wireless-lans-wlc/
├── 09-ccna-mega-lab/
│   ├── configs/
│   ├── docs/
│   └── screenshots/
├── .gitignore
└── README.md
```

---

## Lab Progress Tracker

**Status Legend:** `⬜ Pending` · `🟨 In Progress` · `✅ Done`

### 01 — Network Fundamentals & CLI

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 01 | Day 1 | Intro to Packet Tracer | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-01-intro-to-packet-tracer) | ⬜ Pending |
| 02 | Day 2 | Connecting Devices (Interfaces & Cables) | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-02-connecting-devices) | ⬜ Pending |
| 03 | Day 3 | OSI Model (TCP/IP) | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-03-osi-model-tcp-ip) | ⬜ Pending |
| 04 | Day 4 | Basic Device Security (Intro to CLI) | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-04-basic-device-security-cli) | ⬜ Pending |
| 05 | Day 6 | Analyzing Ethernet Switching | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-06-analyzing-ethernet-switching) | ⬜ Pending |
| 06 | Day 8 | Configuring IPv4 Addresses | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-08-configuring-ipv4-addresses) | ⬜ Pending |
| 07 | Day 9 | Configuring Switch Interfaces | Packet Tracer (`.pkt`) | [Open](./01-network-fundamentals-and-cli/day-09-configuring-switch-interfaces) | ⬜ Pending |

### 02 — Routing Basics & VLSM

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 08 | Day 11 (Lab 1) | Configuring Static Routes | Packet Tracer (`.pkt`) | [Open](./02-routing-basics-and-vlsm/day-11-lab1-configuring-static-routes) | ⬜ Pending |
| 09 | Day 11 (Lab 2) | Troubleshooting Static Routes | Packet Tracer (`.pkt`) | [Open](./02-routing-basics-and-vlsm/day-11-lab2-troubleshooting-static-routes) | ⬜ Pending |
| 10 | Day 12 | Life of a Packet | Packet Tracer (`.pkt`) | [Open](./02-routing-basics-and-vlsm/day-12-life-of-a-packet) | ⬜ Pending |
| 11 | Day 15 | Subnetting (VLSM) | Packet Tracer (`.pkt`) | [Open](./02-routing-basics-and-vlsm/day-15-subnetting-vlsm) | ⬜ Pending |

### 03 — Layer 2 Switching & Redundancy

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 12 | Day 16 | VLANs (Part 1) | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-16-vlans-part-1) | ⬜ Pending |
| 13 | Day 17 | VLANs (Part 2) | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-17-vlans-part-2) | ⬜ Pending |
| 14 | Day 18 | Multilayer Switching (VLANs Part 3) | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-18-multilayer-switching-vlans-part-3) | ⬜ Pending |
| 15 | Day 19 | DTP / VTP | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-19-dtp-vtp) | ⬜ Pending |
| 16 | Day 20 | Analyzing STP | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-20-analyzing-stp) | ⬜ Pending |
| 17 | Day 21 | Configuring STP *(v1.1: PortFast, BPDU Guard/Filter, Root Guard, Loop Guard)* | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-21-configuring-stp) | ⬜ Pending |
| 18 | Day 22 | Rapid STP (RSTP) | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-22-rapid-stp-rstp) | ⬜ Pending |
| 19 | Day 23 | EtherChannel | Packet Tracer (`.pkt`) | [Open](./03-layer2-switching-and-redundancy/day-23-etherchannel) | ⬜ Pending |

### 04 — Dynamic Routing & FHRP

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 20 | Day 24 | Floating Static Routes | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-24-floating-static-routes) | ⬜ Pending |
| 21 | Day 25 | Configuring EIGRP | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-25-configuring-eigrp) | ⬜ Pending |
| 22 | Day 26 | Configuring OSPF (Part 1) | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-26-configuring-ospf-part-1) | ⬜ Pending |
| 23 | Day 27 | Configuring OSPF (Part 2) | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-27-configuring-ospf-part-2) | ⬜ Pending |
| 24 | Day 28 | Configuring OSPF (Part 3) | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-28-configuring-ospf-part-3) | ⬜ Pending |
| 25 | Day 29 | Configuring HSRP | Packet Tracer (`.pkt`) | [Open](./04-dynamic-routing-and-fhrp/day-29-configuring-hsrp) | ⬜ Pending |

### 05 — IPv6 & Traffic Analysis

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 26 | Day 30 | Wireshark Demo (TCP & UDP) | Wireshark (Report / `.md`) | [Open](./05-ipv6-and-traffic-analysis/day-30-wireshark-demo-tcp-udp) | ⬜ Pending |
| 27 | Day 31 | Configuring IPv6 (Part 1) | Packet Tracer (`.pkt`) | [Open](./05-ipv6-and-traffic-analysis/day-31-configuring-ipv6-part-1) | ⬜ Pending |
| 28 | Day 32 | Configuring IPv6 (Part 2) | Packet Tracer (`.pkt`) | [Open](./05-ipv6-and-traffic-analysis/day-32-configuring-ipv6-part-2) | ⬜ Pending |
| 29 | Day 33 | Configuring IPv6 (Part 3) | Packet Tracer (`.pkt`) | [Open](./05-ipv6-and-traffic-analysis/day-33-configuring-ipv6-part-3) | ⬜ Pending |

### 06 — ACLs & IP Services

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 30 | Day 34 | Standard ACLs | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-34-standard-acls) | ⬜ Pending |
| 31 | Day 35 | Extended ACLs | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-35-extended-acls) | ⬜ Pending |
| 32 | Day 36 | CDP & LLDP | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-36-cdp-lldp) | ⬜ Pending |
| 33 | Day 37 | NTP | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-37-ntp) | ⬜ Pending |
| 34 | Day 38 | DNS | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-38-dns) | ⬜ Pending |
| 35 | Day 39 | DHCP | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-39-dhcp) | ⬜ Pending |
| 36 | Day 40 | SNMP | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-40-snmp) | ⬜ Pending |
| 37 | Day 41 | Syslog | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-41-syslog) | ⬜ Pending |
| 38 | Day 42 | SSH | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-42-ssh) | ⬜ Pending |
| 39 | Day 43 | FTP & TFTP | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-43-ftp-tftp) | ⬜ Pending |
| 40 | Day 44 | Static NAT | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-44-static-nat) | ⬜ Pending |
| 41 | Day 45 | Dynamic NAT | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-45-dynamic-nat) | ⬜ Pending |
| 42 | Day 46 | Voice VLANs (QoS Part 1) | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-46-voice-vlans-qos-part-1) | ⬜ Pending |
| 43 | Day 47 | QoS (Part 2) | Packet Tracer (`.pkt`) | [Open](./06-acls-and-ip-services/day-47-qos-part-2) | ⬜ Pending |

### 07 — Network Security & Architectures

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 44 | Day 48 | Kali Linux Demo (Security Fundamentals) | Kali Linux (Notes / `.md`) | [Open](./07-network-security-and-architectures/day-48-kali-linux-demo-security) | ⬜ Pending |
| 45 | Day 49 | Port Security | Packet Tracer (`.pkt`) | [Open](./07-network-security-and-architectures/day-49-port-security) | ⬜ Pending |
| 46 | Day 50 | DHCP Snooping | Packet Tracer (`.pkt`) | [Open](./07-network-security-and-architectures/day-50-dhcp-snooping) | ⬜ Pending |
| 47 | Day 51 | Dynamic ARP Inspection (DAI) | Packet Tracer (`.pkt`) | [Open](./07-network-security-and-architectures/day-51-dynamic-arp-inspection-dai) | ⬜ Pending |
| 48 | Day 52 | STP & FHRP Synchronization (LAN Architectures) | Packet Tracer (`.pkt`) | [Open](./07-network-security-and-architectures/day-52-stp-fhrp-synchronization) | ⬜ Pending |
| 49 | Day 53 | GRE Tunnels (WAN Architectures) | Packet Tracer (`.pkt`) | [Open](./07-network-security-and-architectures/day-53-gre-tunnels) | ⬜ Pending |
| 50 | Day 54 | Oracle VirtualBox (Virtualization & Cloud) | VirtualBox (Notes / `.md`) | [Open](./07-network-security-and-architectures/day-54-oracle-virtualbox-cloud) | ⬜ Pending |

### 08 — Wireless LAN (WLC)

| # | Day | Lab / Project | Tool | Folder | Status |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 51 | Day 58 | Wireless LANs (WLC Configuration) | Packet Tracer (`.pkt`) | [Open](./08-wireless-lan-wlc/day-58-wireless-lans-wlc) | ⬜ Pending |

### 09 — Capstone: CCNA Mega Lab

Folder: [`09-ccna-mega-lab/`](./09-ccna-mega-lab) — Auto-graded `.pka` activity simulating a three-tier dual-office enterprise network (`Office A` & `Office B`) across **9 parts** ([Walkthrough Video](https://www.youtube.com/watch?v=2p7-MluKAgE) · [Lab Files](https://jitl.jp/mega-lab)).

| Part | Title | Key Technologies & Tasks | Status |
| :---: | :--- | :--- | :---: |
| 1 | Initial Setup | Hostnames, `enable secret` (Type 9 / Type 5), local user account, console line hardening | ⬜ Pending |
| 2 | VLANs & L2 EtherChannel | PAgP & LACP, trunks (`no negotiate`, Native VLAN `1000`), VTPv2, access/voice/WLC ports, unused port shutdown | ⬜ Pending |
| 3 | IP Addresses, L3 EtherChannel & HSRP | R1/core/distribution addressing, L3 EtherChannel (PAgP), HSRPv2 across 4 subnets per office | ⬜ Pending |
| 4 | Rapid Spanning Tree Protocol | Rapid-PVST+, Root Bridge alignment with HSRP Active, PortFast (including trunk), BPDU Guard | ⬜ Pending |
| 5 | Static & Dynamic Routing | OSPF Area 0 (`point-to-point`, passive interfaces), floating static default route redistributed via ASBR | ⬜ Pending |
| 6 | Network Services | DHCP pools + Option 43 & relay, DNS (`A`/`CNAME`), NTP (MD5 auth), SNMP (RO), Syslog, FTP iOS upgrade, SSHv2 (RSA 4096 + ACL), Static NAT, Dynamic PAT, LLDP | ⬜ Pending |
| 7 | Security | Extended ACL, Port Security (`sticky` + `restrict`), DHCP Snooping (no Option 82, rate limiting), Dynamic ARP Inspection | ⬜ Pending |
| 8 | IPv6 | Static GUA, EUI-64, `ipv6 enable`, recursive & floating fully specified default routes | ⬜ Pending |
| 9 | Wireless LAN | WLC dynamic interface, WPA2-PSK (AES) WLAN, LWAP association verification | ⬜ Pending |

> **Save Tip:** In the `.pka` Mega Lab, run `copy running-config startup-config` (`do write`) on each device because the automated grader checks `startup-config`.

---

## Lecture-Only Days (No Practical Lab)

Days **5, 7, 10, 13, 14, 55–57,** and **59–63** (including CCNA v1.1 topics: **AI & Machine Learning**, **REST API Authentication**, and **Terraform**) contain theory lectures and quizzes only, with no standalone Packet Tracer lab files.

---

## Related Portfolio Repositories

- **`02-network-engineering-lab`** — Complementary labs covering Subnetting/VLSM, topology design, Wireshark packet analysis, and local port/service auditing.
- **`enterprise-3tier-campus-network-lab`** — Standalone 3-tier campus network implementation featuring VLSM, LACP, Rapid-PVST+, Multi-Area OSPF, HSRPv2, DHCP Relay, and DHCP Snooping.

---

## Credits & Disclaimer

All course material, lab topologies, and instructional walkthroughs belong to **Jeremy McDowell ([Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab))**. This repository documents my personal lab solutions, configurations, and study notes for educational and portfolio purposes.