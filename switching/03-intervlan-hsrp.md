# Inter-VLAN routing and HSRP

## Goal

Give every user VLAN a default gateway that keeps working if either distribution switch fails, and line the gateway up with the STP root so traffic takes the shortest path.

## 1. Addressing plan

One IPv4 /24 and one IPv6 /64 per VLAN, with the VLAN number in the third octet and the IPv6 subnet ID:

| VLAN | IPv4 subnet | IPv6 prefix | DS1 | DS2 | HSRP virtual IP |
| --- | --- | --- | --- | --- | --- |
| 10 Data | `10.10.10.0/24` | `2001:db8:10:10::/64` | .251 | .252 | .253 |
| 11 Voice | `10.10.11.0/24` | `2001:db8:10:11::/64` | .251 | .252 | .253 |
| 12 Server | `10.10.12.0/24` | `2001:db8:10:12::/64` | .251 | .252 | .253 |
| 13 Wireless | `10.10.13.0/24` | `2001:db8:10:13::/64` | .251 | .252 | .253 |
| 14 Guest | `10.10.14.0/24` | `2001:db8:10:14::/64` | .251 | .252 | .253 |
| 15 NetMgmt | `10.10.15.0/24` | `2001:db8:10:15::/64` | .251 | .252 | .253 |

## 2. SVIs on both distribution switches

```
! DS1 (DS2 is identical with .252 / ::252)
ip routing
ipv6 unicast-routing
interface vlan 10
 ip address 10.10.10.251 255.255.255.0
 ipv6 address 2001:db8:10:10::251/64
 no shutdown
! ...VLANs 11–15 the same way
```

AS1 is a Layer 2 switch, so it only gets a management address in VLAN 15 and a gateway:

```
interface vlan 15
 ip address 10.10.15.1 255.255.255.0
 ipv6 address 2001:db8:10:15::1/64
ip default-gateway 10.10.15.251
ipv6 route ::/0 2001:db8:10:15::251
```

**Test from AS1:** pinged both gateways in its own VLAN (`.251`, `.252`) and both switches' addresses in VLAN 10. Reaching another VLAN proves inter-VLAN routing works. At this point AS1's gateway is DS1's real address, so if DS1 dies AS1 loses its gateway. That's the problem HSRP fixes.

## 3. HSRP

Each VLAN gets a virtual IP (`.253`) that either switch can answer for. Priorities match the STP roots from the [campus switch block](01-campus-switch-block.md): DS1 is root for VLANs 10–12, DS2 for 13–15.

```
! DS1: active for 10–12, standby for 13–15
interface vlan 10
 standby 10 ip 10.10.10.253
 standby 10 priority 105
 standby 10 preempt
interface vlan 13
 standby 13 ip 10.10.13.253
 standby 13 priority 96
 standby 13 preempt
! ...11, 12 like 10; 14, 15 like 13

! DS2: the mirror image
interface vlan 10
 standby 10 ip 10.10.10.253
 standby 10 priority 96
 standby 10 preempt
interface vlan 13
 standby 13 ip 10.10.13.253
 standby 13 priority 105
 standby 13 preempt
```

The group number matches the VLAN number, so `show standby brief` is easy to read. Hosts then use `.253` as their default gateway.

## 4. Check the alignment

- `show standby brief`: DS1 **Active** for 10–12, DS2 **Active** for 13–15.
- `show spanning-tree root`: same split for the roots.

So for every VLAN, the switch that's the Layer 2 root is also the Layer 3 gateway.

## 5. Failover test

Started a continuous ping from a host in VLAN 10 to something outside the VLAN, then shut DS1's VLAN 10 SVI. DS2 went **Active** for group 10 after a few dropped pings (HSRP's default 10-second hold time), and the ping carried on. Brought the SVI back: thanks to `preempt` and the higher priority, DS1 took the active role back.

## Verification

```
show standby brief
show standby vlan 10
show ip interface brief
show spanning-tree root
```

## Notes

- Without `preempt`, the active role stays wherever it moved during an outage, even after the preferred switch recovers.
- This lab used HSRP **version 1**. Version 2 is needed for IPv6 groups and for group numbers above 255, and it uses a different virtual MAC range.
- If the HSRP active router and the STP root are on different switches, traffic from the access switch crosses the DS1–DS2 link to reach its gateway. It works, but takes an extra hop.
