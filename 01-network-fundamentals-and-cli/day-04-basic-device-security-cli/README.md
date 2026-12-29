# Day 4 Lab — Basic Device Security (Intro to CLI)

> **Scope:** First hands-on Cisco IOS CLI configuration lab — hostname setup, Privileged EXEC protection (`enable password` vs `enable secret`), password encryption, and configuration saving.

## Objective
Navigate Cisco IOS CLI modes (User EXEC, Privileged EXEC, and Global Configuration), protect Privileged EXEC access on `R1` and `Switch1`, compare Type 7 obfuscation vs Type 5 (MD5) hashing in `running-config`, and persist changes to `startup-config`.

## Topology Screenshot
![Day 4 Topology](./topology.png)

## Devices Configured
- **`R1`** (Router)
- **`Switch1`** (Switch) *(recommended to repeat all commands on both devices)*

## Lab Steps Summary (10 Steps)

| Step | Task | Verification / Expected Result |
| :---: | :--- | :--- |
| 1 | Set hostnames (`R1`, `Switch1`) | Prompt updates from default `Router` / `Switch` |
| 2 | Set unencrypted `enable password CCNA` | Configures Privileged EXEC password |
| 3 | Exit to User EXEC and test `enable` | Prompts for password; allows 3 attempts before rejecting (`Bad secrets`) |
| 4 | Run `show running-config` | `enable password CCNA` appears in **plaintext** |
| 5 | Enable `service password-encryption` | Applies Type 7 encryption to plaintext passwords |
| 6 | Run `do show running-config` from Global Config | Shows `enable password 7 <string>` |
| 7 | Set `enable secret Cisco` | Configures Type 5 (MD5) hashed secret |
| 8 | Exit and test both passwords | `CCNA` fails; `Cisco` succeeds (`enable secret` overrides `enable password`) |
| 9 | Run `show running-config` | Both Type `7` (`enable password`) and Type `5` (`enable secret`) entries are visible |
| 10 | Save config to NVRAM and verify | `show startup-config` contains the saved configuration |

## Cisco IOS Configuration (`R1` — repeat on `Switch1`)

```ios
enable
configure terminal
hostname R1

! Step 2: Unencrypted enable password
enable password CCNA

! Step 5: Encrypt plaintext passwords (Type 7)
service password-encryption

! Step 7: Stronger Privileged EXEC secret (Type 5 - MD5)
enable secret Cisco

! Step 10: Save running-config to startup-config (any one of the 3 commands)
end
copy running-config startup-config
! Alternatives: write  |  write memory
```

## Verification Commands

```ios
! Shortcuts practiced: en (enable), conf t (configure terminal), sh run (show running-config)
! Ambiguity check: e? lists both enable and exit

show running-config
do show running-config   ! From Global Configuration mode
show startup-config
```

## Key Security Takeaways

| Command | Config Type | Algorithm / Protection | Strength & Precedence |
| :--- | :---: | :--- | :--- |
| `enable password` (alone) | Plaintext | None | Readable by anyone viewing `running-config` |
| `service password-encryption` | Type `7` | Reversible obfuscation | Prevents shoulder-surfing only; easily cracked |
| `enable secret` | Type `5` | MD5 hash | Stronger than Type 7; **overrides** `enable password` when both exist |

> **CLI Note:** In Packet Tracer you can click directly on a device's `CLI` tab for convenience, whereas on physical hardware you must connect via a computer to the **Console** port. Also, failing to save `running-config` to `startup-config` causes changes to be lost on reboot.

## Status
- [x] Configured hostnames on `R1` and `Switch1`
- [x] Tested `enable password`, `service password-encryption` (Type 7), and `enable secret` (Type 5)
- [x] Verified precedence of `enable secret` over `enable password`
- [x] Saved configuration to `startup-config` and verified with `show startup-config`
- [ ] Optional: Export topology screenshot (`topology.png`)

## Reference
- Video Walkthrough: [Free CCNA | Basic Device Security | Day 4 Lab](http://www.youtube.com/watch?v=SDocmq1c05s)