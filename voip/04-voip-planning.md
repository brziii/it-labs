# VoIP migration planning

## Scenario

Move a company from old analog phones to VoIP, and plan for two sizes: a **50-user** office and a **5,000-user** office.

## What the plan covered

- **Switching**: PoE (802.3af/at) access switches for the phones, Layer 3 at distribution for the large office, with a PoE power budget per switch.
- **Voice VLAN and QoS**: phones on their own VLAN, traffic marked DSCP EF (46) for voice media and CS3 for signalling, and priority queuing end to end.
- **Bandwidth**: about 25% of users on calls at the same time, sized per codec.
- **Phones**: HD voice, PoE powered, chosen for budget and features.
- **PBX and SIP trunks**: cloud-hosted vs on-premises PBX, compared on call volume, cost and scale.
- **Diagrams and cost breakdown** for both offices, with sourced vendor pricing.

## Bandwidth reference

| Codec | Payload | Per call (with IP/UDP/RTP + Ethernet overhead) |
| --- | --- | --- |
| G.711 | 64 kbps | ~87 kbps |
| G.729 | 8 kbps | ~31 kbps |

Example: 5,000 users × 25% = 1,250 calls at the same time × 87 kbps ≈ **109 Mbps** of voice with G.711, before data traffic.
