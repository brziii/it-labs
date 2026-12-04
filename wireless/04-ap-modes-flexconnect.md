# AP modes and FlexConnect

## AP modes I worked with

| Mode | What it does | Where I used it |
| --- | --- | --- |
| Local | Serves clients and tunnels all traffic to the WLC over CAPWAP | Default for the campus |
| FlexConnect | Serves clients and switches traffic locally at the remote site. Can keep working if the WLC is unreachable | Remote-site AP |
| Monitor | Scans only, serves no clients | Rogue detection |
| Sniffer | Captures 802.11 frames on a channel and sends them to Wireshark on a PC | Packet capture lab |
| SE-Connect | Full-spectrum analysis using Cisco Spectrum Expert / CleanAir | Finding non-Wi-Fi interference |
| Bridge (mesh) | Root AP and mesh AP build a wireless backhaul between two wired networks | Point-to-point bridge lab |

## FlexConnect remote-site lab

1. Planned addressing for a main site and a remote site, connected by routed links.
2. Configured the switches. A FlexConnect AP's port is a **trunk**, because it switches client VLANs locally.
3. Created WLANs and RADIUS settings, and used **AP Groups** so the remote AP only broadcasts the SSIDs that site needs.
4. Converted the remote AP to FlexConnect and mapped each WLAN to a local VLAN.
5. Verified connected mode: clients get addresses from the remote site's VLAN, not the controller's.
6. **Controller failure test**: cut the path to the WLC. Clients on the locally switched WLAN stayed connected (standalone mode). Then restored the link and confirmed the AP rejoined.

```
config ap mode flexconnect <ap-name>
config ap flexconnect vlan enable <ap-name>
config ap flexconnect vlan native 10 <ap-name>
config ap flexconnect vlan wlan 1 21 <ap-name>
config wlan flexconnect local-switching 1 enable
config wlan apgroup add REMOTE-SITE
config wlan apgroup interface-mapping add REMOTE-SITE 1 employee
```

## Sniffer mode

Set an AP to Sniffer on one channel and pointed it at a PC running Wireshark. Captured frames arrive as UDP 5555 (Airopeek encapsulation). Wireshark can be set to decode them as 802.11 to show beacons, probes and the authentication/association exchange.

## Notes

- Changing an AP's mode reboots it.
- In standalone mode, centrally switched WLANs go down. Only locally switched ones keep working, and 802.1X needs a local or backup RADIUS server to authenticate new clients.
