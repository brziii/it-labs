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

1. **AD DS**: set a static IP, installed the role, and promoted the server to a domain controller.
2. Created a `Wireless` security group and test users.
3. **AD CS**: installed an Enterprise Root CA so domain members trust its certificates automatically.
4. **NPS**: installed Network Policy and Access Services, registered it in AD, and enrolled a server certificate for PEAP.
5. Added the WLC as a **RADIUS client** with a shared secret.
6. Created a **network policy**: allow members of `Wireless`, using PEAP-MSCHAPv2 with the CA-issued certificate.
7. On the WLC: added the RADIUS server and set the Employee WLAN to WPA2/WPA3-Enterprise with 802.1X.
8. Opened UDP 1812/1813 on the server firewall and tested logins with valid users, users outside the group, and wrong passwords.

## Key configuration

```powershell
Install-WindowsFeature AD-Domain-Services, ADCS-Cert-Authority, NPAS -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCA
netsh nps add registeredserver
New-ADGroup -Name Wireless -GroupScope Global -GroupCategory Security
```

WLC:

```
config radius auth add 1 10.10.10.5 1812 ascii <shared-secret>
config wlan disable 1
config wlan radius_server auth add 1 1
config wlan security wpa akm 802.1x enable 1
config wlan enable 1
```

## Verification

- WLC: `show radius summary`, `show client detail <mac>`, and the client's policy state reaching `RUN`.
- NPS: Event Viewer, **Custom Views > Server Roles > Network Policy and Access Services**. Event 6272 means access granted, 6273 means denied, and the reason code says why.

## Notes

| | WPA2 | WPA3 |
| --- | --- | --- |
| Personal | PSK: one shared password, vulnerable to offline guessing once a handshake is captured | SAE: resists offline dictionary attacks and gives forward secrecy |
| Enterprise | 802.1X with a unique login per user | 802.1X plus required management-frame protection (and optional 192-bit mode) |

- Most failures I saw came from the shared secret not matching, NPS not registered in AD, or the client not trusting the server certificate.
- Policy order in NPS matters. The first matching policy wins.
