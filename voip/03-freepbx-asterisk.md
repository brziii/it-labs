# FreePBX / Asterisk

## What I built

1. **Installed FreePBX** (Asterisk with a web GUI) on Linux and completed the first-time setup.
2. Created **PJSIP extensions** and registered **3CX softphones** on two Windows VMs, then called between them.
3. Set up a **SIP trunk** to an upstream provider (registration username, secret, and server).
4. Built **outbound routes** with **dial patterns** for local and long-distance numbers, and placed calls through the trunk.
5. **Physical IP phones**: provisioned desk phones on the network, registered them, and tested calls and video calls.

## Dial patterns

| Pattern | Matches |
| --- | --- |
| `NXXNXXXXXX` | 10-digit local number |
| `1NXXNXXXXXX` | Long distance |
| `9\|NXXNXXXXXX` | Dial 9 for an outside line. The 9 is removed before the call goes out the trunk |

(`N` = 2–9, `X` = 0–9.)

## Useful commands

```
asterisk -rvvv
pjsip show endpoints
pjsip show registrations
core show channels
```

## Notes

- If a phone registers but has one-way audio, it is almost always NAT, or the RTP port range is blocked by a firewall.
- The trunk status in `pjsip show registrations` has to show **Registered** before outbound routes can work.
