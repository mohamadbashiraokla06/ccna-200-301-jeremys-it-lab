# CCNA 200-301 Labs — Troubleshooting Log

A running log of technical issues, Packet Tracer version quirks, and Git errors encountered while completing **Jeremy's IT Lab — CCNA 200-301** labs on **Windows** with **Cisco Packet Tracer `9.0.1`**.

---

## 1. Git Push Rejected (`fetch first`) — Day 1

- **Symptom:** Running `git push` after committing Day 1 (`c859611`) failed with:
  ```text
  ! [rejected] main -> main (fetch first)
  error: failed to push some refs
  ```
- **Root Cause:** The remote GitHub branch contained a commit that did not exist locally (e.g., an edit or upload made directly on GitHub). `git status` still showed `up to date` based on cached local tracking data.
- **Resolution:**
  ```powershell
  git pull --rebase origin main
  git push
  ```
  Avoid `git push --force` so remote history is not overwritten.
- **Related Prompt (VS Code / PowerShell):** The *"untrusted publisher"* warning for `shellIntegration.ps1` is a routine PowerShell execution-policy prompt for VS Code's terminal integration and is unrelated to Git.

---

## 2. Fiber Cables (`S` / `M`) Rejected by Cisco `2911` — Day 2

- **Symptom:** Connecting Cisco `2911` routers with Packet Tracer `9.0.1` fiber cables (`S` Single-Mode or `M` Multi-Mode) failed.
- **Root Cause:**
  1. The `2911` router ships with built-in copper RJ-45 ports only (no fiber SFP ports).
  2. Starting with Packet Tracer `9.0.0+`, fiber cables are split into **`S` (Single-Mode)** and **`M` (Multi-Mode)** and must match the installed SFP transceiver.
  3. The `GLC-LH-SMD` SFP module available for the `2911` accepts **`S` (Single-Mode)** only and rejects **`M`**.
- **Resolution:**
  1. Open the `2911` **`Physical`** tab and **power off** the router.
  2. Install **`HWIC-1GE-SFP`** in an empty HWIC slot, then insert **`GLC-LH-SMD`** into the module's SFP cage.
  3. **Power on** the router and connect using **`S` (Single-Mode Fiber)**.
  4. Document that `R3 ↔ R4` (`250 m`) theoretically calls for **Multi-Mode (`M`)**, but **`S`** was used to keep the `2911` hardware model. (To test `M` directly, use `ISR4321`/`ISR4331` with `GLC-GE-100FX`.)

---

## 3. Red Link Triangles on Routers When Building from Scratch — Day 3

- **Symptom:** Router links (`SW1 Fa0/2 ↔ R1 Gig0/0` and `R1 Gig0/1 ↔ R2 Gig0/0`) showed red triangles, unlike the green links at the start of the course video.
- **Root Cause:** Cisco `2911` interfaces are administratively down (`shutdown`) by default, whereas the course video opened a **pre-configured `.pkt` file** from `jitl.jp/ccna-files` with interfaces, IP addresses, OSPF, and DHCP already enabled.
- **Resolution:**
  - **Recommended:** Download and open the official pre-configured lab files (essential for troubleshooting labs such as Day 11 Lab 2).
  - **Manual fix (bring links up):** Run `no shutdown` on `R1` (`Gig0/0`, `Gig0/1`) and `R2` (`Gig0/0`). Switch ports turn green after Spanning Tree convergence (~30 s, or press **Fast Forward Time**).

---

## 4. Packet Tracer Version Differences (`8.2` Course Files vs `9.0.1`)

- **Issue:** The course videos use older Packet Tracer releases (e.g., `8.2`), while local labs run on **`9.0.1`**.
- **Compatibility Rules:**
  - **Backward compatibility:** `9.0.1` opens older `.pkt`/`.pka` files (always open via **`File > Open`** after logging into Cisco NetAcad/Skills For All, rather than double-clicking).
  - **No forward compatibility:** Files saved in `9.0.1` generally cannot be opened in `8.2.x`. Keep the exact version noted in the root `README.md`.
  - **Side-by-side option:** Packet Tracer `8.2.2` can be installed in a separate folder alongside `9.0.1` if any legacy activity script or grading item misbehaves (known reports exist for Extended ACL grading issues on v9 in the CCNA Mega Lab).

---

## 5. `ARP` Packet Not Appearing in Simulation Mode — Day 6

- **Symptom:** Running `ping 192.168.1.3` from `PC1` in Day 6 did not visibly display an `ARP` message.
- **Common Causes:**
  1. **Populated ARP cache:** A previous ping (e.g., in Realtime Mode) already cached the target MAC address, so `PC1` skipped `ARP Request` and sent `ICMP` directly.
  2. **`ARP` filter disabled:** `ARP` was unchecked under **Simulation Panel > Edit Filters**.
  3. **Wrong mode:** Running the ping while in **Realtime Mode** instead of **Simulation Mode**.
  4. **Overlapping PDU icons:** `ICMP` and `ARP` envelopes stacked on top of `PC1` on the canvas, hiding `ARP` visually.
  5. **Simulation Mode refresh glitch:** Packet Tracer occasionally fails to render the first frame cycle in Simulation Mode until reset.
- **Verified Reset & Fix Procedure:**
  1. Switch to **Simulation Mode** and click **Reset Simulation**.
  2. Click **Edit Filters** and ensure **`ARP`** and **`ICMP`** are enabled.
  3. On `PC1 > Desktop > Command Prompt`, clear the ARP table and ping again:
     ```text
     arp -a
     arp -d
     ping 192.168.1.3
     ```
  4. Optionally clear switch MAC tables first to match the initial lab state:
     ```ios
     clear mac address-table dynamic
     ```
  5. Click **Capture / Forward** and watch the **`Event List`** table (not only the canvas icons).
- **Status:** Resolved ✅
---

## 6. Ping Failed Despite Valid Router Configs (`PC1` Gateway Typo) — Day 11 Lab 1

- **Symptom:** `ping 192.168.3.1` from `PC1` failed even though `show ip interface brief` showed `up / up` on `R1`, `R2`, and `R3` and `show ip route` showed valid routes on all three routers.
- **Root Cause:** `ipconfig` on `PC1` showed a typo in the **Default Gateway** (`192.186.1.254` instead of `192.168.1.254`). `PC2` was configured correctly (`192.168.3.254`). Because `PC1` pointed to a nonexistent gateway, off-subnet traffic never reached `R1`.
- **Secondary Note (`R2` Static Route):** Configuring `ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0` marked the remote subnet as `directly connected`, causing reliance on Proxy ARP across the Ethernet link. Replacing it requires explicitly removing the old entry first:
  ```ios
  no ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0
  ip route 192.168.1.0 255.255.255.0 192.168.12.1
  ```
- **Resolution:** Corrected `PC1`'s Default Gateway to `192.168.1.254` and re-verified `ping 192.168.3.1` succeeded.
- **Lesson Learned:** Always verify **end-host** `ipconfig` settings alongside router `show ip interface brief` and `show ip route` — transposed octets (`186` vs `168`) are easy to overlook visually.
- **Status:** Resolved ✅
---

## 7. Static Route Removal vs. Interface IP Overwrite (Load-Balancing Pitfall) — Day 11 Lab 2

- **Context:** Intentional 3-fault troubleshooting lab on the Day 11 topology (`R1`: wrong next-hop `192.168.12.3`; `R2`: wrong exit interface `g0/0`; `R3`: wrong `G0/0` IP `192.168.23.3`).
- **Key Pitfall (`R2`):** Adding the corrected static route (`ip route 192.168.3.0 255.255.255.0 g0/1`) **without** removing the incorrect route (`g0/0`) keeps **both** entries in the routing table, causing the router to **load balance** traffic across both the valid and broken paths.
- **IOS Contrast (`R3`):** Configuring `ip address 192.168.13.3 255.255.255.0` on `g0/0` **automatically replaces** `192.168.23.3` — no `no ip address` command is needed beforehand.
- **Fast Cleanup Workflow:**
  1. Run `show running-config | include ip route` to print the exact route line.
  2. Copy and paste the line in Global Config mode, press `Ctrl + A`, type `no `, and press Enter.
  3. Confirm removal with `do show ip route` before saving with `write memory`.
- **Status:** Resolved ✅