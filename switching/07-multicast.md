# Multicast

## Goal

A server in the data center streams training video to group `235.1.2.3`. Get the stream to receivers in the same VLAN, then to receivers in other networks. Before that, rebuild the data-center VLAN with DHCPv4 and DHCPv6 on real IOS routers.

| Device | Role |
| --- | --- |
| DCE1 | Data-center edge router (VLAN gateway, `10.10.192.254`) |
| Server1 | Router acting as DHCP server, then as the multicast receiver |
| Server2 | Router acting as a DHCP client |
| IE1 | Internet edge router |

## 1. Data-center VLAN with DHCP

1. Addressed DCE1 and Server1 and checked Server1 could ping inside and outside the VLAN.
2. Made **Server1** the DHCPv4 server for the VLAN:
   ```
   ip dhcp excluded-address 10.10.192.1 10.10.192.19
   ip dhcp pool LOCAL
    network 10.10.192.0 255.255.255.0
    default-router 10.10.192.254
   ```
3. Made Server1 a **stateless DHCPv6** server (options only: DNS server and domain name) and bound the pool to its VLAN interface:
   ```
   ipv6 dhcp pool LOCAL6
    dns-server 2001:db8:1:1::1
    domain-name lab.example
   interface g0/0
    ipv6 dhcp server LOCAL6
    ipv6 nd ra suppress
   ```
4. DCE1 didn't send Router Advertisements yet, so clients had no IPv6 gateway. On DCE1's VLAN interface I turned on RAs with the **O flag**, telling clients "build your own address with SLAAC, then ask DHCPv6 for the options":
   ```
   interface g0/1
    ipv6 nd other-config-flag
   ```
   `ipv6 nd ra suppress` on Server1 keeps it out of clients' router lists, so only DCE1 acts as the gateway.
5. Configured **Server2** as a client (`ip address dhcp`, `ipv6 address autoconfig`, `ipv6 dhcp client information refresh minimum`) and checked:
   - `show dhcp lease`: it got an IPv4 address from the pool.
   - `show ipv6 dhcp interface`: it got the DNS server and domain name.
   - Pings outside the VLAN over IPv4 and IPv6 worked.

## 2. Connect the data center to the internet edge

```
! DCE1
interface g0/2
 ip address 203.0.113.2 255.255.255.252
 ipv6 address fe80::2 link-local
ip route 0.0.0.0 0.0.0.0 g0/2 203.0.113.1 220
ipv6 route ::/0 g0/2 fe80::1 220

! IE1
interface g0/3
 ip address 203.0.113.1 255.255.255.252
 ipv6 address fe80::1 link-local
ip route 10.10.192.0 255.255.224.0 203.0.113.2 220
ipv6 route 2001:db8:10:c0::/59 g0/3 fe80::2 220
```

A static route to a link-local next hop needs the exit interface, because `fe80::` addresses only mean something on one link. Server1 could then ping IE1's loopback over IPv4 and IPv6.

## 3. Multicast inside the VLAN

On a router, `ip igmp join-group` makes an interface act like a host that has joined the group, so it answers pings to the group address:

```
! Server1 (receiver)
interface g0/0
 ip igmp join-group 235.1.2.3
```

`ping 235.1.2.3` from DCE1 got a reply from Server1's address. Before the join, it only got dots.

## 4. Multicast routing to other networks

Inside the VLAN, the stream needs only IGMP. Beyond it, routers have to forward multicast:

```
! DCE1
ip multicast-routing
interface range g0/1 , g0/2
 ip pim dense-mode

! IE1
ip multicast-routing
interface g0/3
 ip pim dense-mode
```

`ping 235.1.2.3` from IE1 then got replies from the receiver in the data center. For the challenge, I added a second group (`234.5.6.7`) the same way.

## Verification

```
show ip igmp groups
show ip pim neighbor
show ip pim interface
show ip mroute
ping 235.1.2.3
```

## Notes

- IGMP runs between hosts and their first router (who wants the group). PIM runs between routers (how to get the traffic there).
- `ip routing`, `ipv6 unicast-routing` and `ip multicast-routing` are three separate switches. Without the last one, the stream stays inside the source VLAN even if receivers elsewhere have joined.
- **Dense mode** floods the stream everywhere and prunes back where nobody listens, which is fine for a small lab. **Sparse mode** only sends where receivers ask and needs a rendezvous point.
- `224.0.1.40` is the Cisco Auto-RP discovery group. Routers join it automatically when PIM is enabled, which is why it shows up in `show ip igmp groups`.
- In `show ip mroute`, `(*,G)` means "any source for this group" and `(S,G)` means traffic from a specific source is flowing.
