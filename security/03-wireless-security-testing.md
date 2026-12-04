# Wireless security testing (authorized lab)

> Done only against my own WLANs and my own test phone, on a Cisco 3504 WLC in an isolated lab set up for this. Never run these tools against networks or clients you don't own or have written permission to test.

## Goal

Prove to myself why legacy Wi-Fi protections are weak and what the newer ones actually stop, using Kali Linux with aircrack-ng and Wireshark against two WLANs I built on the WLC:

| WLAN | Security | For |
| --- | --- | --- |
| `Employee` | WPA2/WPA3-Enterprise (802.1X / RADIUS) | Deauth + PMF test |
| `Guest` | WPA2-Personal (PSK) | Handshake capture + dictionary attack |

Everything was on 2.4 GHz, channel 1/6/11, so a cheap USB adapter could see it. The 5 GHz radios were turned off.

## Setup: adapter into monitor mode

```bash
sudo apt install -y realtek-rtl88xxau-dkms   # driver for the USB adapter
sudo airmon-ng check kill                     # stop NetworkManager etc. that grab the radio
sudo airmon-ng start wlan0                     # interface becomes wlan0mon
iwconfig                                        # confirm "Mode:Monitor"
```

Monitor mode lets the adapter capture nearby 802.11 frames without joining any network.

## 1. Passive scanning and the hidden SSID

```bash
sudo airodump-ng wlan0mon                            # list every AP and client
sudo airodump-ng --essid Guest --bssid <BSSID> -c 6 wlan0mon
```

From the output I recorded each WLAN's **BSSID** (the AP radio's MAC), channel, encryption and cipher, then connected my phone and watched it appear in the **STATION** list as a client of my Guest WLAN. (Phones use randomized MACs now, so the station MAC isn't the hardware one.)

**Hidden SSID:** I set up a separate WLAN with SSID broadcast off to find it blind. In airodump it showed as `<length: 0>`. I captured on its channel in Wireshark and filtered for the frames that still carry the name when a client joins:

```
wlan.fc.type_subtype == 0x04 || wlan.fc.type_subtype == 0x05 || wlan.fc.type_subtype == 0x00
```

(probe request / probe response / association request). The SSID appeared in an information element as soon as a client reconnected. **Takeaway:** hiding the SSID hides nothing; the beacons still go out and the name leaks the moment a client talks to the AP.

## 2. Deauthentication, with and without PMF

Put the adapter on the Employee WLAN's channel and sent a short burst of forged deauth frames at my own phone:

```bash
sudo airmon-ng start wlan0 1     # lock to channel 1 (the WLAN's channel)
sudo aireplay-ng --deauth 5 -a <AP_BSSID> -c <CLIENT_MAC> wlan0mon
```

| Employee WLAN setting | Result |
| --- | --- |
| **PMF Disabled** (WLANs → Employee → Security → Layer 2) | The phone accepted the forged frames and dropped off, then reconnected |
| **PMF Required** | The phone ignored the forged frames and stayed connected |

Confirmed it in Wireshark with:

```
wlan.fc.type == 0 && wlan.fc.subtype == 12
```

which shows the deauth frames, their spoofed source (the AP's BSSID), the reason code, and whether the **Protected** flag is set.

**Takeaway:** 802.11w (PMF) cryptographically protects management frames after association, so a forged unprotected deauth is rejected. It does **not** stop RF jamming. Set PMF back to Required after testing.

## 3. WPA2-Personal handshake capture and dictionary attack

Set the Guest WLAN to WPA2-Personal with a deliberately weak password, then:

```bash
# Capture on the Guest WLAN's BSSID/channel, writing to files
sudo airodump-ng --bssid <BSSID> -c 6 -w guestcap wlan0mon
```

Reconnecting my phone generated a fresh **4-way handshake**, which airodump flagged at the top of the screen. I didn't need an attack to force it; a reconnect was enough.

In Wireshark the `eapol` filter showed the four EAPOL-Key messages. Then offline:

```bash
sudo aircrack-ng guestcap-01.cap -w /usr/share/wordlists/rockyou.txt
```

| Password used | Dictionary attack |
| --- | --- |
| A common word in the wordlist | **Recovered** in seconds |
| A long random passphrase | Not found |

**Takeaway:** the PSK never goes over the air, but a captured handshake lets an attacker test guesses offline for free. WPA3-Personal (SAE) changes how the password derives keys, so passive offline guessing like this doesn't work. Restored the Guest WLAN's real password and WPA2/WPA3 settings afterward.

## What this means for defense

| Weakness shown | Fix |
| --- | --- |
| Offline guessing of a captured PSK | WPA3-SAE, or long random passphrases at minimum |
| One shared password for everyone | WPA2/WPA3-**Enterprise** (802.1X), a unique login per user — see [802.1X / RADIUS lab](../wireless/02-8021x-radius.md) |
| Forged deauth / disassociation | Require **PMF** (mandatory in WPA3) |
| "Hidden" SSID treated as security | Don't rely on it; it adds nothing |
| Rogue APs | WLC rogue detection, monitor-mode APs, wireless IPS |

Also hardened the Guest WLAN while I was in there: **peer-to-peer blocking → Drop** (so guests can't reach each other), and reviewed the WLC's **Best Practices → Security** dashboard for anything still unchecked.

## Tools

`airmon-ng` (monitor mode) · `airodump-ng` (capture/scan) · `aireplay-ng` (deauth) · `aircrack-ng` (offline crack) · Wireshark (frame analysis).
