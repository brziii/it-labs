# Guest access, captive portal and Lobby Admin

## What I built

1. **Employee WLAN tuned for voice**: Platinum QoS profile, WMM required, and roaming-assistance features (802.11k neighbour lists, 802.11v BSS transition).
2. **Guest WLAN** on its own VLAN and subnet, with Layer 3 **web authentication** using the controller's internal captive portal.
3. A restricted **Lobby Admin** account whose only job is creating time-limited guest users. It can't change anything else on the controller.
4. Created guest accounts with a set lifetime as the lobby admin and logged in through the portal.
5. Tested **randomized MAC addresses** on phones against MAC filtering, and looked at **local client profiling** (device type detected from DHCP and HTTP).

## Key configuration

```
! Guest WLAN: open at Layer 2, web auth at Layer 3
config wlan create 2 Guest Guest
config wlan interface 2 guest
config wlan security wpa disable 2
config wlan security web-auth enable 2

! Lobby admin account
config mgmtuser add lobby <password> lobby-admin

! Guest user valid for 8 hours
config netuser add visitor01 <password> wlan 2 userType guest lifetime 28800
```

## Verification

- `show client detail <mac>`: the guest moves from `WEBAUTH_REQD` to `RUN` after logging in.
- `show netuser summary` lists the guest accounts and when they expire.
- Logged in as the lobby admin to confirm it only sees the guest-management page.

## Notes

- Randomized (private) MAC addresses break MAC filtering and MAC-based tracking, because the phone shows a different MAC on each network. Portal logins or 802.1X are more reliable ways to identify users.
- Guest traffic should only reach the internet. Keep it on a separate VLAN and block it from internal subnets, using an ACL on the switch or the WLC.
