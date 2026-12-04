# Dynamic routing: EIGRP and OSPF

## Goal

Replace static routes between the campus block (DS1, DS2) and the core (CR1) with a dynamic routing protocol, for IPv4 and IPv6. I did it once with EIGRP and once with OSPF on the same layout.

| Transit link | Addressing |
| --- | --- |
| CR1 ↔ DS1 | VLAN 16, `10.10.16.0/24` (CR1 `.1`, DS1 `.6`) |
| CR1 ↔ DS2 | Routed port, `10.10.17.0/24` (CR1 `.1`, DS2 `.7`) |
| DS1 ↔ DS2 | Layer 3 EtherChannel Po3, `10.10.67.0/24` (`.6`, `.7`) |

IPv6 mirrors it with `2001:db8:10:<x>::/64`.

## 1. Rebuild the block from a clean slate (both labs)

1. Wiped each switch so no old config could interfere:
   ```
   write erase
   delete vlan.dat
   ! then in config mode
   no vlan 1-4094
   vtp mode transparent
   ```
2. Traced the actual cabling with `show cdp neighbors` and drew a map before configuring anything.
3. Rebuilt the trunk between DS1 and DS2 (`default interface` first to clear old settings), created VLANs 10–15, and put back the SVIs from [Inter-VLAN routing](03-intervlan-hsrp.md).
4. **Test:** from AS1, pinged both gateways in VLAN 15 and both switches' addresses in VLAN 10.
5. Addressed the three transit links (CR1 as in [Static routing and NAT](04-static-routing-nat.md)), built Po3 as a Layer 3 LACP bundle, and pinged across every link.
6. Put PAT back on CR1 so the campus could reach the internet once routes were in.

## 2. EIGRP

To compare the two config styles, **CR1 and DS1 run named mode** and **DS2 runs classic mode**. They still peer, because it's the same protocol underneath.

### Turn it on

```
! CR1 (named mode)
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 10
  network 10.10.16.0 0.0.0.255
  network 10.10.17.0 0.0.0.255
 address-family ipv6 unicast autonomous-system 10
  af-interface loopback 1
   shutdown              ! keep the "internet" loopback out of EIGRPv6

! DS1 (named mode)
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 10
  network 10.10.0.0 0.0.255.255
 address-family ipv6 unicast autonomous-system 10

! DS2 (classic mode): IPv6 is enabled per interface, and the process starts shut down
router eigrp 10
 network 10.10.0.0 0.0.255.255
ipv6 router eigrp 10
 no shutdown
interface g1/0/24
 ipv6 eigrp 10
interface port-channel 3
 ipv6 eigrp 10
interface range vlan 10-15
 ipv6 eigrp 10
```

Named mode turns on EIGRPv6 for every IPv6 interface automatically. Classic mode needs `ipv6 eigrp` on each interface.

### Check it, in this order

1. `show ip eigrp interfaces` / `show ipv6 eigrp interfaces`: which interfaces are running EIGRP.
2. `show ip eigrp neighbors` / `show ipv6 eigrp neighbors`: CR1 had DS1 and DS2, and DS1 and DS2 had each other over Po3.
3. `show ip eigrp topology`: successors and feasible successors.
4. `show ip route eigrp`: the `D` routes.
5. `show ip protocols`: AS number, networks, K values.

### Tune it

**Hellos only on transit links**, so user VLANs still get advertised but nobody on them can form an adjacency:

```
! DS1 (named)
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 10
  af-interface default
   passive-interface
  af-interface vlan 16
   no passive-interface
  af-interface port-channel 3
   no passive-interface

! DS2 (classic)
router eigrp 10
 passive-interface default
 no passive-interface g1/0/24
 no passive-interface port-channel 3
```

**Default route from CR1** (CR1 has a static default to the internet):

```
router eigrp CAMPUS
 address-family ipv4 unicast autonomous-system 10
  topology base
   redistribute static
 address-family ipv6 unicast autonomous-system 10
  af-interface vlan 16
   summary-address ::/0
  af-interface vlan 17
   summary-address ::/0
```

**Summarize the campus toward the core**, so CR1 sees one route instead of six:

```
! DS1 (named)
af-interface vlan 16
 summary-address 10.10.0.0 255.255.192.0
! DS2 (classic)
interface g1/0/24
 ip summary-address eigrp 10 10.10.0.0 255.255.192.0
 ipv6 summary-address eigrp 10 2001:db8:10::/58
```

After that, `show ip route` on CR1 had one `10.10.0.0/18` entry from each switch. On DS1/DS2 the summary shows as a route to `Null0`, which is normal: it catches traffic for unused subnets in the range.

**Extras I tried:**
- **Leak map:** let `10.10.10.0/24` through DS1's summary (`summary-address ... leak-map`), so CR1 prefers DS1 for the Data VLAN.
- **Metric by hand:** classic metric for Po3 = (10⁷ / 1,000,000 + 10 µs / 10) × 256 = **2816**, matching `show ip eigrp topology`.
- **Timers** (`hello-interval 3`, `hold-time 12`) and **bandwidth-percent** to limit EIGRP's share of a link.

## 3. OSPF

OSPFv2 for IPv4 and OSPFv3 for IPv6, **multi-area**: transit links in **area 0**, the user VLANs in **area 10**. That makes DS1 and DS2 area border routers, which is what allows summarization. Enabled per interface instead of with `network` statements:

```
! CR1
interface vlan 16
 ip ospf 1 area 0
 ipv6 ospf 1 area 0
interface vlan 17
 ip ospf 1 area 0
 ipv6 ospf 1 area 0

! DS1 (DS2 the same, with g1/0/24 instead of vlan 16)
interface vlan 16
 ip ospf 1 area 0
 ipv6 ospf 1 area 0
interface port-channel 3
 ip ospf 1 area 0
 ipv6 ospf 1 area 0
interface range vlan 10-15
 ip ospf 1 area 10
 ipv6 ospf 1 area 10
```

### Check it

`show ip ospf interface brief` → `show ip ospf neighbor` (every transit neighbour **FULL**) → `show ip ospf database` → `show ip route ospf` (`O` and `O IA` routes) → `show ip protocols`, plus the `ipv6` versions.

### Tune it

```
! DS1 / DS2: hellos only on transit links
router ospf 1
 passive-interface default
 no passive-interface port-channel 3
 no passive-interface vlan 16        ! g1/0/24 on DS2
ipv6 router ospf 1
 passive-interface default
 no passive-interface port-channel 3
 no passive-interface vlan 16

! CR1: send the default route (CR1 becomes an ASBR)
router ospf 1
 default-information originate
ipv6 router ospf 1
 default-information originate always

! DS1: summarize area 10 into area 0
router ospf 1
 area 10 range 10.10.0.0 255.255.192.0
ipv6 router ospf 1
 area 10 range 2001:db8:10::/58
```

On DS2 I used `area 10 range ... not-advertise` to see the difference: it **hides** the range entirely instead of summarizing it, so CR1 only learned the campus through DS1.

The default route showed up on DS1/DS2 as `O*E2`: external, type 2, where the cost doesn't grow as it crosses the network.

## Notes

| | EIGRP | OSPF |
| --- | --- | --- |
| Type | Advanced distance vector (DUAL) | Link state (SPF) |
| Metric | Bandwidth + delay | Cost (reference bandwidth ÷ interface bandwidth) |
| Backup path | Feasible successor ready in the topology table | Recalculated from the LSDB |
| Summarize where | Any interface | Area border routers (or ASBRs for externals) |
| Admin distance | 90 internal / 170 external | 110 |

- **EIGRP neighbours need:** the same AS number, matching K values, the same subnet on the link, and matching authentication. Hello/hold timers don't have to match.
- **OSPF neighbours need:** the same area, subnet and mask, hello/dead timers, area type, authentication and MTU, plus unique router IDs. A neighbour stuck in **EXSTART/EXCHANGE** is usually an MTU mismatch.
- Set router IDs by hand. Otherwise they come from interface addresses and can change after a reload.
