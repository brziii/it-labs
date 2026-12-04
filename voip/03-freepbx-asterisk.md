# FreePBX / Asterisk

Built an open-source PBX: FreePBX (Asterisk with a web GUI), softphones on two Windows VMs, and a SIP trunk for calling local and long-distance numbers.

## 1. Install FreePBX

1. Built a Linux VM on the same lab network as the Windows VMs.
2. Ran the official FreePBX install script as root. It installs Asterisk, Apache, MariaDB, PHP and the FreePBX framework.
3. Browsed to the server's IP and finished first-time setup: admin account, notification email, then **Apply Config**.

## 2. Extensions and softphones

1. **Applications → Extensions → Add Extension → Add New SIP [chan_pjsip] Extension**.
2. Gave each one an extension number (`101`, `102`), a display name and a **secret** (the SIP password), then **Submit** and **Apply Config**.
3. Installed the **3CX softphone** on each Windows VM and set up a SIP account:

   | 3CX field | Value |
   | --- | --- |
   | Extension / ID | `101` (or `102`) |
   | Password | the extension's secret |
   | Server (I am in the office) | FreePBX IP |

4. Both showed as registered, and I called 101 ↔ 102.

## 3. SIP trunk to a provider

1. **Connectivity → Trunks → Add Trunk → Add SIP (chan_pjsip) Trunk**.
2. **General**: trunk name and outbound caller ID.
3. **pjsip Settings → General**:

   | Field | Value |
   | --- | --- |
   | Username | the account the provider issued |
   | Secret | its password |
   | Authentication | Outbound |
   | Registration | Send |
   | SIP Server / port | the provider's IP, 5060 |

4. **Submit → Apply Config**, then checked the trunk was **Registered** (Reports → Asterisk Info → Registries, or `pjsip show registrations`).

## 4. Outbound routes and dial patterns

**Connectivity → Outbound Routes → Add Outbound Route**: named the route, picked the trunk under **Trunk Sequence**, and added these on the **Dial Patterns** tab:

| Prepend | Prefix | Match pattern | What it does |
| --- | --- | --- | --- |
| | | `NXXNXXXXXX` | 10-digit local number, sent as dialled |
| | | `1NXXNXXXXXX` | Long distance |
| | `9` | `NXXNXXXXXX` | Dial 9 for an outside line. The 9 is stripped before the call goes out |

(`N` = 2–9, `X` = 0–9.) Then **Submit → Apply Config** and placed a local and a long-distance call from a softphone.

## Useful commands

```
asterisk -rvvv              # Asterisk console with verbose output
pjsip show endpoints        # extensions and their contact/status
pjsip show registrations    # trunk registration state
core show channels          # active calls
```

## Notes

- Nothing changes until **Apply Config** is clicked. Forgetting it is the most common reason a new extension "doesn't work".
- The trunk has to show **Registered** before outbound routes can use it.
- One-way audio usually means NAT or a firewall blocking the RTP port range (10000–20000 UDP by default), not a SIP problem: signalling worked or the call wouldn't have connected.
