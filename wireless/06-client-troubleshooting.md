# Wireless client troubleshooting

## Setup

One AP and two WLANs: **Employee** (WPA2/WPA3-Enterprise with RADIUS) and **Guest** (WPA2-Personal/PSK).

## Method

Break one thing at a time, reproduce the failure from the client, then find the evidence on the controller before fixing it.

| Fault introduced | What the client saw | Where the evidence was |
| --- | --- | --- |
| Wrong PSK | Keeps asking for the password | Client details stuck in 4-way handshake. `debug client` shows a MIC failure |
| Wrong RADIUS shared secret | 802.1X times out | RADIUS stats show timeouts or bad authenticators. NPS logs nothing |
| User not in the allowed AD group | Rejected after entering credentials | NPS event 6273 with the policy reason |
| Dynamic interface on the wrong VLAN | Connects but gets a 169.254.x.x address | Client stuck in `DHCP_REQD` |
| WLAN disabled or not in the AP group | SSID not visible | `show wlan summary`, AP group mapping |

## Useful commands

```
show client summary
show client detail <mac>
show radius auth statistics
show msglog
show traplog
debug client <mac>
debug dot1x events enable
debug aaa events enable
debug disable-all
```

## Notes

- The policy manager state in `show client detail` tells you which stage failed: `8021X_REQD`, `DHCP_REQD`, `WEBAUTH_REQD`, or `RUN` (fully connected).
- Always run `debug disable-all` when you finish. Debugs left running on a production controller cause problems.
