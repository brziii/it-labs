# Wireless security testing (authorized lab)

> Done only on lab equipment set up for this testing, in an isolated lab. Never test against networks you don't own or don't have written permission to test.

## Goal

See for myself why legacy Wi-Fi security is weak and what the newer protections actually stop.

## 1. Discovery

- Put a USB wireless adapter into **monitor mode** on Kali Linux.
- Listed nearby networks and connected clients, including the BSSID, channel and encryption.
- Found a **hidden SSID**: hiding the name doesn't hide the network. The SSID shows up as soon as a client probes for it or reconnects.

## 2. Deauthentication with and without PMF

| Test | Result |
| --- | --- |
| PMF (802.11w) disabled | Forged deauthentication frames knocked the test client off the WLAN |
| PMF required | The client ignored the forged frames and stayed connected |

Looked at the deauthentication frames in Wireshark (`wlan.fc.type_subtype == 0x0c`) to see the reason codes and the spoofed source address.

## 3. WPA2-Personal handshake capture

- Captured the **4-way handshake** from a test client joining a WPA2-PSK guest WLAN, and found the EAPOL frames in Wireshark (`eapol`).
- Ran an offline **dictionary attack** against the capture. A weak passphrase from a wordlist was recovered. A long random passphrase was not.

## What this means for defense

| Weakness | Fix |
| --- | --- |
| Offline guessing of PSKs | WPA3-SAE, or long random passphrases at the very least |
| Shared passwords | WPA2/WPA3-Enterprise (802.1X) with a unique login per user. See [802.1X lab](../wireless/02-8021x-radius.md) |
| Deauthentication / disconnect attacks | Require Protected Management Frames (mandatory with WPA3) |
| Hidden SSIDs as "security" | Don't rely on them. They add no real protection |
| Rogue APs | WLC rogue detection, monitor-mode APs, wireless IPS |
