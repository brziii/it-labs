# BGP at the internet edge

## Topology

Built in **GNS3** (running in a WSL Ubuntu VM) with consoles in MobaXterm. The enterprise has two internet edge routers, **IE1** and **IE2**, behind which sit core routers CR1/CR2 and distribution switches DS1/DS2. Both edge routers peer with one provider router, **ISP1**.

| | Value |
| --- | --- |
| Enterprise ASN | `65535.1` (4-byte, asdot) |
| ISP1 ASN | `65500.100` |
| IE1 ↔ ISP1 | `198.51.100.8/30` |
| IE2 ↔ ISP1 | `198.51.100.16/30`, MD5-authenticated |
| IE1 ↔ IE2 | `10.10.62.0/30` |

## 1. Troubleshoot the existing network

The project came pre-addressed with three deliberate mistakes (two IPv4, one IPv6). To find them quickly I ran named-mode EIGRP everywhere inside, then looked for links with no neighbour:

```
router eigrp LAB
 address-family ipv4 unicast autonomous-system 10
  network 10.10.0.0 0.0.255.255
 address-family ipv6 unicast autonomous-system 10
```

`show eigrp address-family ipv4 neighbors` on each router showed which links had no adjacency. On those, comparing `show ip interface brief` on both ends turned up the wrong addresses and masks, and `show ipv6 interface brief` found the IPv6 one. Once they were fixed, every link formed a neighbour.

## 2. eBGP to the provider

```
! IE1
router bgp 65535.1
 bgp asnotation dot
 neighbor 198.51.100.9 remote-as 65500.100

! IE2 (provider requires MD5)
router bgp 65535.1
 bgp asnotation dot
 neighbor 198.51.100.17 remote-as 65500.100
 neighbor 198.51.100.17 password <shared-secret>
```

Without `bgp asnotation dot`, IOS shows the ASN as the 32-bit integer `4294901761` instead of `65535.1`.

`show ip bgp summary` then showed both sessions **Established** with prefixes received.

## 3. End-to-end connectivity

Inside hosts still couldn't reach the internet: the provider didn't know the enterprise routes, and the inside routers didn't know the internet routes.

```
! IE1: advertise one summary for the whole enterprise
router bgp 65535.1
 network 10.10.63.1 mask 255.255.255.255
 aggregate-address 10.10.0.0 255.255.0.0 summary-only

! IE1: give the internal network the BGP routes
router eigrp LAB
 address-family ipv4 unicast autonomous-system 10
  topology base
   redistribute bgp 65535.1 metric 1000 50 1 255 1500
```

- `network` advertises IE1's loopback (an exact match in the routing table), which gives `aggregate-address` something to summarize.
- `summary-only` sends just the /16, not every internal subnet.
- EIGRP needs a seed metric (bandwidth, delay, reliability, load, MTU) for redistributed routes, or it ignores them.

Then pinged `8.8.8.8` from a DS1/DS2 VLAN interface successfully.

## 4. iBGP between the edge routers

```
! IE1
router bgp 65535.1
 neighbor 10.10.62.2 remote-as 65535.1
! IE2
router bgp 65535.1
 neighbor 10.10.62.1 remote-as 65535.1
```

With both edge routers sharing what they learned, `show ip bgp` showed two paths to each provider prefix, and the enterprise picked IE1's (best-path tie-breakers: older eBGP path, then lowest router ID).

## 5. Path control: send one destination out IE2

Requirement: traffic to `100.64.0.1` leaves through IE2 while everything else stays on IE1. I raised **local preference** on IE2 for that prefix only. IE2 passes it to IE1 over iBGP, so IE1 also prefers the IE2 path.

```
! IE2
ip prefix-list ONE-DEST seq 5 permit 100.64.0.0/24
route-map PREFER-IE2 permit 10
 match ip address prefix-list ONE-DEST
 set local-preference 200
route-map PREFER-IE2 permit 20
router bgp 65535.1
 neighbor 198.51.100.17 route-map PREFER-IE2 in
end
clear ip bgp 198.51.100.17 soft in
```

The empty `permit 20` sequence is important. Without it, the route-map's implicit deny drops every other prefix from ISP1. Afterwards, `show ip bgp 100.64.0.0` on IE1 showed the best path via IE2 with local preference 200, and `traceroute 100.64.0.1` from inside went through IE2.

## Verification

```
show ip bgp summary
show ip bgp
show ip bgp 100.64.0.0
show ip bgp neighbors 198.51.100.9 advertised-routes
show ip route bgp
traceroute 100.64.0.1
```

## Notes

- `198.51.100.0/24` and `203.0.113.0/24` are documentation ranges, and `100.64.0.0/10` is carrier-grade NAT space. They're safe to use in labs because they're never routed on the internet.
- Local preference controls how traffic **leaves** your AS (higher wins, shared over iBGP). AS-path prepending and MED influence how traffic **comes in**.
- A neighbour stuck in `Active` or `Idle` usually means a wrong neighbour address, a wrong remote AS, a password mismatch, or no route to the peer.
- Route-map changes on an established session need `clear ip bgp <peer> soft in` (or soft out) before they take effect.
