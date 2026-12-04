# Static routing and NAT

## Goal

Connect the campus block to the core and out to the internet, with a backup path if the primary link fails.

## What I built

1. Point-to-point /30 (IPv4) and /64 (IPv6) links from DS1 and DS2 to the core router CR1.
2. Static default routes on DS1 and DS2 pointing at CR1.
3. **Floating static routes** on CR1: the primary route to the user VLANs goes through DS1, and a backup route with a higher administrative distance goes through DS2.
4. **PAT (NAT overload)** on the edge so private addresses can reach the internet.
5. Tested that internal networks could reach a simulated internet loopback, and that unknown destinations failed before NAT and default routing were added.

## Key configuration

```
! DS1 and DS2
ip route 0.0.0.0 0.0.0.0 10.10.255.2
ipv6 route ::/0 2001:db8:10:ff::2

! CR1: primary via DS1, floating backup via DS2 (AD 10)
ip route 10.10.0.0 255.255.0.0 10.10.255.1
ip route 10.10.0.0 255.255.0.0 10.10.255.5 10

! CR1: PAT to the internet
access-list 1 permit 10.10.0.0 0.0.255.255
interface g0/0/0
 ip nat inside
interface g0/0/1
 ip nat outside
ip nat inside source list 1 interface g0/0/1 overload
```

## Verification

```
show ip route static
show ipv6 route static
show ip nat translations
show ip nat statistics
traceroute 1.1.1.1
```

## Notes

- A floating static route only shows up in the routing table after the primary route disappears. Shutting the DS1 link and watching `show ip route` was the clearest way to see it.
- IPv6 has no NAT here. The IPv6 prefixes are routed end to end.
