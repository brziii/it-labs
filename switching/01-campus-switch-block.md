# Campus switch block: VLANs, trunks and Spanning Tree

## Topology

A three-switch block: two distribution switches (**DS1**, **DS2**) and one access switch (**AS1**), fully meshed with redundant links. A core router (**CR1**) sits above the distribution layer.

```
          CR1
         /   \
      DS1 === DS2
         \   /
          AS1
```

## What I built

1. Factory-defaulted every switch and gave each a hostname that shows its location and role.
2. Created the VLAN plan and set VTP to transparent so VLANs are added deliberately on each switch.
3. Turned inter-switch links into 802.1Q trunks with a dedicated, unused native VLAN.
4. Put every unused port into a "parking lot" VLAN and shut it down.
5. Moved STP from the default to Rapid PVST+ (and later MST), and placed the root bridges on purpose.
6. Hardened the edge with PortFast, BPDU Guard and Root Guard.

| VLAN | Name | Purpose |
| --- | --- | --- |
| 10 | Data | User PCs |
| 11 | Voice | IP phones |
| 12 | Server | Servers |
| 13 | Wireless | Wireless clients |
| 14 | Guest | Guest access |
| 15 | NetMgmt | Device management |
| 222 | ParkingLot | Unused ports (shut down) |
| 333 | Native | Native VLAN on trunks, carries no users |

## Key configuration

```
vtp mode transparent
vlan 10
 name Data
vlan 11
 name Voice
! ...remaining VLANs
vlan 222
 name ParkingLot
vlan 333
 name Native

interface range g1/0/7-24
 switchport mode access
 switchport access vlan 222
 shutdown

interface range g1/0/1-4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 333
 switchport trunk allowed vlan 1,10-15,333
```

### STP root placement and load balancing

DS1 is root for half the VLANs and backup root for the rest; DS2 is the mirror image. That way both uplinks carry traffic instead of one sitting blocked.

```
! DS1
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10-12 root primary
spanning-tree vlan 13-15 root secondary

! DS2
spanning-tree mode rapid-pvst
spanning-tree vlan 13-15 root primary
spanning-tree vlan 1,10-12 root secondary
```

### Edge protection

```
! AS1 user-facing ports
interface range g1/0/5-6
 spanning-tree portfast
 spanning-tree bpduguard enable

! DS1/DS2 downlinks toward the access layer
interface g1/0/1
 spanning-tree guard root
```

## Verification

```
show vlan brief
show interfaces trunk
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree root
show interfaces status err-disabled
```

## Notes

- Watching default STP first was useful: with every bridge priority at 32768, the switch with the lowest MAC becomes root, which is often the oldest or weakest switch.
- PortFast only belongs on ports facing end devices. BPDU Guard err-disables the port if a switch gets plugged in there.
- Root Guard goes on the distribution side of downlinks, so an access switch can never take over as root.
- Keep the STP root and the HSRP active router on the same switch for each VLAN, otherwise traffic takes an extra hop across the inter-switch link (see [Inter-VLAN routing and HSRP](03-intervlan-hsrp.md)).
