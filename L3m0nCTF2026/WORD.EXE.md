# WORD.EXE

**Category:** Forensics  
**Author:** Scarly  

## Challenge

A Counter-Strike LAN, October 2018. The anti-cheat flags one player, who deletes everything before anyone can look. What's left is two packet captures:

- `server_recording.pcapng`: an official reference recording
- `forsaken_pc.pcapng`: the capture from the player's PC

The story is based on the 2018 CS:GO cheating incident involving a player called *forsaken* and a program called `word.exe`.

## Solution

### 1. Sort the signal from the noise

Each capture has two interfaces: Ethernet (link type 1) and USBPcap (link type 249). The Ethernet side is background noise: ARP, DNS, UDP game traffic and a few HTTP requests. In the player's capture, one of them carries `TDNtMG57bjB0X3RoM19mbDRnX2gzcjN9`, which is base64 for `L3m0n{n0t_th3_fl4g_h3r3}`. That is a decoy.

### 2. Find the keyboard

The USB side has two HID devices:

| Device | Endpoint | Report size | Type |
|---|---|---|---|
| 3 | `0x81` | 8 bytes | keyboard |
| 4 | `0x82` | 4 bytes | mouse |

Both captures contain exactly **1216** keyboard reports.

### 3. Compare the two captures

A keyboard report is `[modifiers, reserved, key1 ... key6]`. If you decode the player's keycodes on their own you get garbage, because some values aren't valid HID key codes. The server capture is the same match without the tampering, so use it as a baseline.

Subtract the keycode byte (`report[2]`) of the server from the player's, report by report:

```
delta = (player[2] - server[2]) mod 256
```

The result is 0 almost everywhere. It is non-zero at exactly 25 reports, and each delta is the ASCII code of one flag character. For example, at report 144 the server has `0x07` and the player has `0x53`; the difference is 76, which is `L`.

The keys that carry the flag are ordinary game inputs (mostly W, A, S, D), so the modified reports blend into normal movement.

<details>
<summary>All 25 positions</summary>

| Report | Server | Player | Delta | Char |
|---|---|---|---|---|
| 144 | 0x07 | 0x53 | 76 | L |
| 218 | 0x07 | 0x3a | 51 | 3 |
| 294 | 0x1a | 0x87 | 109 | m |
| 304 | 0x16 | 0x46 | 48 | 0 |
| 316 | 0x1a | 0x88 | 110 | n |
| 346 | 0x20 | 0x9b | 123 | { |
| 372 | 0x15 | 0x7f | 106 | j |
| 392 | 0x04 | 0x79 | 117 | u |
| 448 | 0x0a | 0x7d | 115 | s |
| 526 | 0x16 | 0x4d | 55 | 7 |
| 570 | 0x1a | 0x79 | 95 | _ |
| 634 | 0x07 | 0x6e | 103 | g |
| 676 | 0x1a | 0x4e | 52 | 4 |
| 704 | 0x04 | 0x71 | 109 | m |
| 750 | 0x21 | 0x86 | 101 | e |
| 784 | 0x15 | 0x88 | 115 | s |
| 846 | 0x07 | 0x6c | 101 | e |
| 860 | 0x08 | 0x76 | 110 | n |
| 876 | 0x1a | 0x8d | 115 | s |
| 898 | 0x07 | 0x3a | 51 | 3 |
| 1014 | 0x16 | 0x75 | 95 | _ |
| 1028 | 0x2b | 0x8d | 98 | b |
| 1058 | 0x07 | 0x79 | 114 | r |
| 1088 | 0x1a | 0x4a | 48 | 0 |
| 1096 | 0x14 | 0x91 | 125 | } |

</details>

### 4. Ignore the other decoys

Only the keycode byte matters. Everything else that differs is there to distract you:

- 9 player reports have a phantom Left Shift in the modifier byte.
- 6 player reports have junk in the reserved byte.
- The mouse streams are different on purpose.
- The player's Ethernet traffic has the fake flag above and a "w0rd.exe was never here" HTTP body.

To script it, parse both pcapng files, keep the keyboard reports (endpoint `0x81`, 8 bytes) and print the non-zero deltas as characters.

## Flag

`L3m0n{jus7_g4mesens3_br0}`
