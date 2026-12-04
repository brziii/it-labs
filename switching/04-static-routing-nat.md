# Static routing and NAT

## Goal

Connect the campus switch block (DS1, DS2, AS1) to the core/internet edge router CR1 with static routes, give every user VLAN a gateway on both distribution switches, and get the campus onto the internet with PAT. Dual-stack throughout.

| Link | IPv4 | IPv6 |
| --- | --- | --- |
| CR1 ↔ DS1 (VLAN 16) | `10.10.16.1` / `.6` | `2001:db8:10:16::1` / `::6` |
| CR1 ↔ DS2 (routed port) | `10.10.17.1` / `.7` | `2001:db8:10:17::1` / `::7` |
| User VLANs 10–15 | DS1 `.251`, DS2 `.252` | DS1 `::251`, DS2 `::252` |
| Simulated internet (CR1 Loopback 1) | `1.1.1.1/32` | `2001:db8:1:1::1/128` |

## 1. Core side (CR1)

CR1 has a switch module, so its two campus-facing ports are access ports in VLANs 16 and 17 with an SVI each. The uplink gets its address from upstream DHCP.

```
vtp mode transparent
vlan 16
vlan 17
interface g0/1/0
 switchport mode access
 switchport access vlan 16
interface g0/1/1
 switchport mode access
 switchport access vlan 17
interface vlan 16
 ip address 10.10.16.1 255.255.255.0
 ipv6 address 2001:db8:10:16::1/64
interface vlan 17
 ip address 10.10.17.1 255.255.255.0
 ipv6 address 2001:db8:10:17::1/64
interface loopback 1
 ip address 1.1.1.1 255.255.255.255
 ipv6 address 2001:db8:1:1::1/128
interface g0/0/1
 ip address dhcp
 no shutdown
ip routing
ipv6 unicast-routing
```

First check: CR1 can `ping 8.8.8.8`. If the edge router can't reach the internet, nothing behind it will.

## 2. Distribution uplinks

I did the two uplinks two different ways to compare them:

```
! DS1: SVI in VLAN 16
vlan 16
interface g1/0/24
 switchport mode access
 switchport access vlan 16
interface vlan 16
 ip address 10.10.16.6 255.255.255.0
 ipv6 address 2001:db8:10:16::6/64
ip routing
ipv6 unicast-routing

! DS2: routed port
interface g1/0/24
 no switchport
 ip address 10.10.17.7 255.255.255.0
 ipv6 address 2001:db8:10:17::7/64
ip routing
ipv6 unicast-routing
```

Then pinged each link partner (DS1 ↔ `10.10.16.1`, DS2 ↔ `10.10.17.1`). Layer 2/3 on the link has to work before any routing will.

## 3. Gateways for the user VLANs

Created VLANs 10–15 on DS1 and DS2 and an SVI for each: `.251` on DS1, `.252` on DS2 (the same pattern for IPv6). The inter-switch links were already 802.1Q trunks. AS1 got a management SVI in VLAN 15 with a default gateway:

```
interface vlan 15
 ip address 10.10.15.1 255.255.255.0
ip default-gateway 10.10.15.251
```

## 4. Static routes

**CR1 → campus.** One summary route covers every campus subnet. IPv4 goes to DS1 and IPv6 to DS2, each with a floating backup through the other switch:

```
ip route 10.10.0.0 255.255.192.0 10.10.16.6 220
ip route 10.10.0.0 255.255.192.0 10.10.17.7 221
ipv6 route 2001:db8:10::/58 2001:db8:10:17::7 220
ipv6 route 2001:db8:10::/58 2001:db8:10:16::6 221
```

**Distribution → core.** A default route on each switch:

```
! DS1
ip route 0.0.0.0 0.0.0.0 10.10.16.1 220
ipv6 route ::/0 2001:db8:10:16::1 220
! DS2
ip route 0.0.0.0 0.0.0.0 10.10.17.1 220
ipv6 route ::/0 2001:db8:10:17::1 220
```

**Test:** DS1 and DS2 could ping `1.1.1.1` (proves the default route reaches CR1) but **not** `8.8.8.8`. The pings reach the internet with a private `10.x` source, and nothing out there can route the replies back. That's what NAT fixes.

## 5. PAT on CR1

```
interface g0/0/1
 ip nat outside
interface vlan 16
 ip nat inside
interface vlan 17
 ip nat inside
access-list 10 permit 10.10.0.0 0.0.63.255
ip nat inside source list 10 interface g0/0/1 overload
```

Pinged `8.8.8.8` from DS1 and DS2 again. This time it worked, and the translations showed up on CR1.

## Verification

```
show ip route static
show ipv6 route static
show ip route 0.0.0.0
show ip nat translations
show ip nat statistics
show access-lists
```

## Troubleshooting order I used

1. Can each device ping its link partner? If not, it's addressing, VLAN or cabling.
2. Can it ping `1.1.1.1`? If not, check the default route's next hop (`show ip route 0.0.0.0`).
3. Can it ping `1.1.1.1` but not `8.8.8.8`? It's NAT: check inside/outside and that the ACL covers the source.

## Notes

- The summary `10.10.0.0/18` (`255.255.192.0`) covers VLANs 0–63 in the third octet, which is the whole campus block in this addressing plan. The NAT ACL wildcard `0.0.63.255` matches the same range.
- A floating static route only appears in the routing table once the lower-AD route is gone. Shutting the primary uplink and checking `show ip route` showed the backup take over.
