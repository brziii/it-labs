# Inter-VLAN routing and HSRP

## Goal

Give every user VLAN a default gateway that survives the failure of either distribution switch.

## What I built

1. Designed an addressing plan with an IPv4 and IPv6 subnet per VLAN.
2. Created SVIs on DS1 and DS2 for each VLAN, with `ip routing` and `ipv6 unicast-routing` enabled.
3. Configured HSRP so the hosts use a virtual IP instead of either switch's real address.
4. Matched HSRP active/standby to the STP root/backup root for each VLAN.
5. Added the management VLAN with redundant gateways for both IPv4 and IPv6.

| VLAN | Subnet | DS1 | DS2 | Virtual gateway |
| --- | --- | --- | --- | --- |
| 10 | 10.10.10.0/24 | .252 | .253 | .254 |
| 11 | 10.10.11.0/24 | .252 | .253 | .254 |
| 15 | 10.10.15.0/24 | .252 | .253 | .254 |

## Key configuration

```
! DS1, active for VLAN 10 (it is also STP root for VLAN 10)
interface vlan 10
 ip address 10.10.10.252 255.255.255.0
 ipv6 address 2001:db8:10:10::252/64
 standby version 2
 standby 10 ip 10.10.10.254
 standby 10 priority 110
 standby 10 preempt
 standby 110 ipv6 autoconfig
 standby 110 priority 110
 standby 110 preempt

! DS2, standby for VLAN 10
interface vlan 10
 ip address 10.10.10.253 255.255.255.0
 ipv6 address 2001:db8:10:10::253/64
 standby version 2
 standby 10 ip 10.10.10.254
 standby 110 ipv6 autoconfig
```

## Verification

```
show standby brief
show ip interface brief
show spanning-tree root
ping 10.10.10.254 source vlan 10
```

Failover test: shut DS1's uplink or SVI, watch DS2 become active in `show standby brief`, and confirm a continuous ping from a host keeps going after a short drop.

## Notes

- HSRP version 2 is needed for IPv6 and for group numbers above 255.
- `preempt` lets the higher-priority router take the active role back when it recovers. Without it, the role stays where it moved during the outage.
- The access switch AS1 only needs a management SVI and `ip default-gateway` pointing at the virtual IP.
