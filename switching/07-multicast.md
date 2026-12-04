# Multicast

## Goal

Stream a multicast feed from a server and have it reach receivers in the same VLAN and in other networks.

## What I built

1. Rebuilt and verified dual-stack networking in the data-center VLAN, with a router acting as a DHCP server and another as a DHCP client.
2. Connected the data-center edge router to the internet edge and verified reachability.
3. Configured a server to send a stream to group `239.1.2.3`.
4. Joined receivers to the group with IGMP and confirmed they got the stream inside the VLAN.
5. Enabled multicast routing and PIM so receivers in other networks could also join.

## Key configuration

```
ip multicast-routing
interface g0/0/0
 ip pim sparse-dense-mode
interface g0/0/1
 ip pim sparse-dense-mode

! Simulate a receiver on a router interface
interface loopback 1
 ip igmp join-group 239.1.2.3
```

## Verification

```
show ip igmp groups
show ip pim neighbor
show ip mroute
ping 239.1.2.3
```

## Notes

- IGMP runs between hosts and their first router (who wants the group). PIM runs between routers (how to get the traffic there).
- Without `ip multicast-routing`, the stream stays inside the source VLAN even though the receivers have joined.
- `show ip mroute` shows `(*,G)` and `(S,G)` entries. An `(S,G)` entry means traffic from a specific source is flowing.
