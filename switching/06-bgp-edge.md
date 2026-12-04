# BGP at the internet edge

## Topology

Two internet edge routers (**IE1**, **IE2**) in the enterprise AS, both peering with an upstream provider (**ISP1**) using eBGP.

## What I built

1. Troubleshot the existing campus block first: checked every link partner and documented each addressing or cabling mistake found.
2. Configured eBGP between IE1 and ISP1, and between IE2 and ISP1.
3. Advertised the enterprise prefix and confirmed end-to-end connectivity from inside hosts to provider networks.
4. **Path control**: made traffic to one specific provider destination leave through IE2 instead of IE1.

## Key configuration

```
! IE1
router bgp 65010
 bgp router-id 10.10.254.1
 neighbor 203.0.113.1 remote-as 65000
 network 10.10.0.0 mask 255.255.0.0
ip route 10.10.0.0 255.255.0.0 Null0

! Prefer IE2 for one destination: raise local preference on IE2
ip prefix-list ONE-DEST permit 100.64.0.0/24
route-map PREFER-IE2 permit 10
 match ip address prefix-list ONE-DEST
 set local-preference 200
route-map PREFER-IE2 permit 20
router bgp 65010
 neighbor 198.51.100.1 route-map PREFER-IE2 in
```

## Verification

```
show ip bgp summary
show ip bgp
show ip bgp neighbors 203.0.113.1 advertised-routes
show ip route bgp
traceroute 100.64.0.1
```

## Notes

- A `network` statement only advertises a prefix that is already in the routing table exactly, which is why the Null0 static route is there.
- Local preference controls how traffic **leaves** your AS (higher wins, and it is shared with iBGP peers). AS-path prepending and MED influence how traffic **comes in**.
- A neighbour stuck in `Active` or `Idle` usually means a wrong neighbour address, a wrong remote AS, or no route to the peer.
