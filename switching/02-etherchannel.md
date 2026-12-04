# EtherChannel

## Goal

Bundle the redundant links between switches so STP sees one logical link instead of blocking all but one, giving more bandwidth and faster failover.

## What I built

1. **Layer 2 access port-channels** between the distribution and access switches.
2. Converted them to **Layer 2 trunk port-channels** two ways: changing the port-channel interface, and configuring the member ports as trunks first and then bundling them.
3. A **static ("on")** bundle between DS1 and DS2 to compare with negotiated bundles.
4. **Layer 3 port-channels** toward the core, with an IP address on the port-channel itself.

## Key configuration

```
! LACP trunk bundle, DS1 to AS1
interface range g1/0/1-2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 1 mode active
interface port-channel 1
 switchport trunk native vlan 333

! Static bundle, DS1 to DS2
interface range g1/0/3-4
 channel-group 3 mode on

! Layer 3 EtherChannel, DS1 to CR1
interface range g1/0/23-24
 no switchport
 channel-group 10 mode active
interface port-channel 10
 no switchport
 ip address 10.10.255.1 255.255.255.252
 ipv6 address 2001:db8:10:ff::1/64
```

| Mode | Protocol | Forms a bundle with |
| --- | --- | --- |
| active | LACP (802.3ad) | active or passive |
| passive | LACP | active only |
| desirable | PAgP (Cisco) | desirable or auto |
| auto | PAgP | desirable only |
| on | none | on only |

## Verification

```
show etherchannel summary
show interfaces port-channel 1
show lacp neighbor
show spanning-tree vlan 1
```

In `show etherchannel summary`, `SU` means a Layer 2 bundle that is up, `RU` means a Layer 3 bundle that is up, and `P` marks member ports that are bundled.

## Notes

- Member ports have to match (speed, duplex, trunk/access mode, allowed and native VLANs) or they get suspended.
- Static `on` mode has no negotiation, so a cabling mistake can cause a loop. LACP is the safer default.
- For Layer 3 bundles, `no switchport` must go on the member ports before they join the channel.
