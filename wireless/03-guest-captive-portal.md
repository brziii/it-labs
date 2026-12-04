# Guest access, captive portal and Lobby Admin

All configuration done in the WLC web GUI.

## What I built

1. **Employee WLAN tuned for voice**: Platinum QoS, WMM required, and roaming-assistance features (802.11k neighbour lists, 802.11v BSS transition).
2. **Guest WLAN** on its own VLAN and subnet, with Layer 3 **web authentication** using the controller's internal captive portal.
3. A restricted **Lobby Admin** account whose only job is creating time-limited guest users. It can't change anything else on the controller.
4. Created guest accounts with a set lifetime as the lobby admin and logged in through the portal.
5. Tested **randomized MAC addresses** on phones against MAC filtering, and looked at **local client profiling** (device type detected from DHCP and HTTP).

## Configuration (GUI)

| Task | Where in the WLC GUI |
| --- | --- |
| Voice QoS | **WLANs** > Employee > **QoS**: Platinum (voice), WMM Required |
| 802.11k/v | **WLANs** > Employee > **Advanced**: Neighbor List, BSS Transition |
| Guest web auth | **WLANs** > Guest > **Security > Layer 2**: None. **Layer 3**: Web Policy > Authentication |
| Lobby Admin account | **MANAGEMENT > Local Management Users > New**: User Access Mode **LobbyAdmin** |
| Guest users | Log in as the lobby admin > **New**: username, password, lifetime, WLAN |
| Local profiling | **WLANs** > Employee > **Advanced**: Local Client Profiling (DHCP and HTTP) |

## Verification

- **MONITOR > Clients** > client details: the guest moves from `WEBAUTH_REQD` to `RUN` after logging in.
- **SECURITY > AAA > Local Net Users** lists the guest accounts and when they expire.
- Logged in as the lobby admin to confirm it only sees the guest-management page.

## Notes

- Randomized (private) MAC addresses break MAC filtering and MAC-based tracking, because the phone shows a different MAC on each network. Portal logins or 802.1X are more reliable ways to identify users.
- Guest traffic should only reach the internet. Keep it on a separate VLAN and block it from internal subnets.
