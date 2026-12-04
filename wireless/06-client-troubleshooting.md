# Wireless client troubleshooting

## Setup

One AP and two WLANs: **Employee** (WPA2/WPA3-Enterprise with RADIUS) and **Guest** (WPA2-Personal/PSK).

## Method

Break one thing at a time, reproduce the failure from the client, then find the evidence in the WLC GUI before fixing it.

| Fault introduced | What the client saw | Where the evidence was |
| --- | --- | --- |
| Wrong PSK | Keeps asking for the password | Client details: stuck at the key exchange, never reaches `RUN` |
| Wrong RADIUS shared secret | 802.1X times out | **MONITOR > Statistics > RADIUS Servers**: timeouts. NPS logs nothing |
| User not in the allowed AD group | Rejected after entering credentials | NPS event 6273 with the policy reason |
| Interface on the wrong VLAN | Connects but gets a 169.254.x.x address | Client details: stuck in `DHCP_REQD` |
| WLAN disabled or not in the AP group | SSID not visible | **WLANs** status, AP group mapping |

## Where to look in the WLC GUI

| Page | What it shows |
| --- | --- |
| **MONITOR > Summary** (dashboard) | Overall AP, client and rogue health |
| **MONITOR > Clients** > client MAC | Policy manager state, WLAN, VLAN, IP, security type, RSSI/SNR |
| **MONITOR > Statistics > RADIUS Servers** | Auth requests, rejects and timeouts per server |
| **MANAGEMENT > Logs > Message Logs** | Controller syslog messages |
| **MANAGEMENT > Logs > Config** / trap logs | Events such as AP joins and client exclusions |

## Notes

- The policy manager state in client details tells you which stage failed: `8021X_REQD`, `DHCP_REQD`, `WEBAUTH_REQD`, or `RUN` (fully connected).
- Clients that fail authentication several times can be **excluded** (blocked) for a while. Check **MONITOR > Clients** for excluded clients before assuming the config is still broken.
