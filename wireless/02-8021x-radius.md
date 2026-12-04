# Enterprise Wi-Fi: 802.1X with AD CS and NPS

## Goal

Replace a shared Wi-Fi password with per-user logins checked against Active Directory, so one person leaving means disabling one account, not changing the password for everyone.

## How 802.1X fits together

| Role | In this lab |
| --- | --- |
| Supplicant (client) | Windows laptop |
| Authenticator | Cisco WLC |
| Authentication server | Windows Server 2025 running NPS (RADIUS) |
| Identity store | Active Directory |
| Certificate authority | AD CS Enterprise Root CA |

## What I built

**Windows Server (Server Manager and admin consoles)**
1. Set a static IP, installed **AD DS**, and promoted the server to a domain controller.
2. In **Active Directory Users and Computers**: created a `Wireless` security group and test users.
3. Installed **AD CS** and set it up as an **Enterprise Root CA**, so domain members trust its certificates automatically.
4. Installed **Network Policy and Access Services**. In the NPS console: **Register server in Active Directory**, and enrolled a server certificate for PEAP.
5. **NPS > RADIUS Clients and Servers > RADIUS Clients > New**: added the WLC with a shared secret.
6. **NPS > Policies > Network Policies**: allowed members of `Wireless`, using PEAP (MSCHAPv2) with the CA-issued certificate.
7. Checked that Windows Firewall allows RADIUS (UDP 1812/1813).

**WLC (web GUI)**
1. **SECURITY > AAA > RADIUS > Authentication > New**: NPS server IP, port 1812, and the same shared secret.
2. **WLANs** > Employee WLAN > **Security > Layer 2**: WPA2/WPA3 with **802.1X** as the auth key management.
3. **Security > AAA Servers**: selected the NPS server for authentication.

**Testing**: logged in with a valid user, a user outside the group, and a wrong password.

## Verification

- WLC: **MONITOR > Clients** > client details: the policy manager state reaches `RUN`, and the EAP type is shown. RADIUS server statistics are under **MONITOR > Statistics > RADIUS Servers**.
- NPS: Event Viewer, **Custom Views > Server Roles > Network Policy and Access Services**. Event 6272 means access granted, 6273 means denied, and the reason code says why.

## Notes

| | WPA2 | WPA3 |
| --- | --- | --- |
| Personal | PSK: one shared password, vulnerable to offline guessing once a handshake is captured | SAE: resists offline dictionary attacks and gives forward secrecy |
| Enterprise | 802.1X with a unique login per user | 802.1X plus required management-frame protection (and optional 192-bit mode) |

- Most failures come from the shared secret not matching, NPS not registered in AD, or the client not trusting the server certificate.
- Policy order in NPS matters. The first matching policy wins.
