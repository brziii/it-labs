# Dynamic routing: EIGRP and OSPF

## Goal

Replace static routes between the distribution switches and the core with a dynamic routing protocol, for both IPv4 and IPv6.

## Preparation (same for both labs)

Baselined the switch block, mapped the inter-switch wiring, rebuilt trunks, VLANs and inter-VLAN routing, then addressed the transit links between DS1, DS2 and CR1 and confirmed dual-stack reachability before adding any routing protocol.

## EIGRP

DS1 runs **named-mode** EIGRP and DS2 runs **classic-mode**, to compare the two styles. They still peer, because both modes speak the same protocol.

```
! DS1: named mode (IPv4 and IPv6 in one block)
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 100
  network 10.10.0.0 0.0.255.255
  af-interface default
   passive-interface
  af-interface g1/0/24
   no passive-interface
 address-family ipv6 unicast autonomous-system 100

! DS2: classic mode
router eigrp 100
 network 10.10.0.0 0.0.255.255
 passive-interface default
 no passive-interface g1/0/24
ipv6 router eigrp 100
interface g1/0/24
 ipv6 eigrp 100

! CR1: share the default route
ip route 0.0.0.0 0.0.0.0 <isp-next-hop>
router eigrp 100
 redistribute static
```

Verification: `show ip eigrp interfaces`, `show ip eigrp neighbors`, `show ip eigrp topology`, `show ip route eigrp`, and the IPv6 versions of each.

## OSPF

OSPFv2 for IPv4 and OSPFv3 for IPv6, everything in area 0, with hellos only on transit links.

```
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface g1/0/24
 network 10.10.0.0 0.0.255.255 area 0
ipv6 router ospf 1
 router-id 1.1.1.1
interface g1/0/24
 ipv6 ospf 1 area 0

! CR1: share the default route
router ospf 1
 default-information originate
```

Summarizing the user VLANs (this needs an area boundary, so the user VLANs go into a non-backbone area on the distribution switches):

```
router ospf 1
 area 10 range 10.10.0.0 255.255.240.0
```

Verification: `show ip ospf interface brief`, `show ip ospf neighbor`, `show ip ospf database`, `show ip route ospf`, `show ip protocols`.

## Notes

| | EIGRP | OSPF |
| --- | --- | --- |
| Type | Advanced distance vector (DUAL) | Link state (SPF) |
| Metric | Bandwidth + delay | Cost (based on bandwidth) |
| Backup path | Feasible successor ready in the topology table | Recalculated from the LSDB |
| Admin distance | 90 internal / 170 external | 110 |

- Passive interfaces keep advertising the VLAN subnets but stop sending hellos onto user networks, which is both cleaner and safer.
- Router IDs should be set by hand. Otherwise they are taken from interface addresses and can change.
