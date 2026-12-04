# EtherChannel

## Goal

Bundle the redundant links between switches so STP sees one logical link instead of blocking all but one: more bandwidth, and a member link can fail without an STP reconvergence. Built every type: Layer 2 access, Layer 2 trunk (two ways), static, and Layer 3.

| Bundle | Between | Ports | Negotiation |
| --- | --- | --- | --- |
| Po1 | DS1 ↔ AS1 | g1/0/1-2 ↔ fa0/1-2 | LACP active / passive |
| Po2 | DS2 ↔ AS1 | g1/0/1-2 ↔ fa0/3-4 | PAgP desirable / auto |
| Po2 | DS1 ↔ DS2 | g1/0/3-4 | Static `on` |
| Po3 | DS1 ↔ DS2 | g1/0/5-6 | LACP, Layer 3 |

## 1. Look before changing anything

`show interfaces status` on each switch: every link was `connected` in VLAN 1. By default these are access ports, so they only carry untagged frames for one VLAN.

## 2. Layer 2 access EtherChannel (LACP)

On real hardware I shut the member ports first, so a half-built bundle can't cause a loop:

```
! DS1
interface range g1/0/1-2
 shutdown
 channel-group 1 mode active
 no shutdown

! AS1
interface range fa0/1-2
 channel-group 1 mode passive
```

DS1 first logged `suspended: LACP currently not enabled on the remote port`, which was expected because AS1 wasn't configured yet. As soon as AS1's side went in, both ends logged `Port-channel1, changed state to up`.

## 3. Convert to a trunk: two methods

**Method A: change the port-channel** (members inherit it):

```
! DS1 (and the same on AS1)
interface port-channel 1
 shutdown
 switchport mode trunk
 no shutdown
```

`switchport trunk encapsulation dot1q` was rejected on this switch, because it only supports 802.1Q so there's nothing to choose.

**Method B: make the members trunks first, then bundle them:**

```
! DS2
interface range g1/0/1-2
 switchport mode trunk
 channel-group 2 mode desirable

! AS1
interface range fa0/3-4
 switchport mode trunk
 channel-group 2 mode auto
```

Both methods end with an up, trunking bundle.

## 4. Static bundle between DS1 and DS2

```
interface range g1/0/3-4
 channel-group 2 mode on
```

STP immediately blocked it: `Received 802.1Q BPDU on non trunk Port-channel2 ... Inconsistent port type`. The other side was already trunking and this side wasn't. Setting `switchport mode trunk` on `Po2` cleared it (`Port consistency restored`). With `on` there's no negotiation to catch mismatches, so STP is the only safety net.

## 5. Layer 3 EtherChannel

Member ports have to become routed ports **before** they join the bundle:

```
! DS1 and DS2
interface range g1/0/5-6
 no switchport
 channel-group 3 mode active
interface port-channel 3
 ip address 10.10.67.6 255.255.255.0        ! .7 on DS2
 ipv6 address 2001:db8:10:67::6/64          ! ::7 on DS2
```

This bundle later carried EIGRP and OSPF between the distribution switches ([Dynamic routing](05-eigrp-ospf.md)).

## Verification

```
show etherchannel summary
show etherchannel port-channel
show interfaces port-channel 1
show interfaces trunk
show lacp neighbor
show pagp neighbor
show spanning-tree vlan 1
```

In `show etherchannel summary`, `SU` is a Layer 2 bundle that's up, `RU` is a Layer 3 bundle that's up, `P` marks bundled members, and `s` marks suspended ones.

| Mode | Protocol | Forms a bundle with |
| --- | --- | --- |
| active | LACP (802.3ad) | active or passive |
| passive | LACP | active only |
| desirable | PAgP (Cisco) | desirable or auto |
| auto | PAgP | desirable only |
| on | none | on only |

## Notes

- Member ports have to match (speed, duplex, access/trunk mode, allowed and native VLANs) or they get suspended.
- `passive` + `passive` or `auto` + `auto` never forms a bundle, because neither side starts the negotiation.
- LACP is the safer default. Static `on` can loop if the two ends are cabled or configured differently.
