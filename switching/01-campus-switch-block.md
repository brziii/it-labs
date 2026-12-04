# Campus switch block: VLANs, trunks and Spanning Tree

## Topology

A three-switch block, built on real Catalyst switches and in a Packet Tracer copy of the same hardware: two distribution switches (**DS1**, **DS2**, Catalyst 3650) and one access switch (**AS1**), with redundant links between all three. A core router (**CR1**) sits above the distribution layer.

```
          CR1
         /   \
      DS1 === DS2
         \   /
          AS1
```

## 1. Watch default STP first

1. Cabled the block and gave every device a hostname with its location and role.
2. Ran `show spanning-tree summary` and `show spanning-tree` on each switch, changing nothing:
   - Mode was **PVST** (Cisco's per-VLAN 802.1D).
   - Every bridge priority was the default `32769` (32768 + VLAN 1), so the root was chosen by the **lowest base MAC**. Here that happened to be DS1, but on another bench it could just as easily be the access switch.
   - Ports showed as **Desg** (sends BPDUs toward downstream switches) or **Altn**/**BLK** (an alternate path to the root, blocked so there's no loop).
3. Moved all three switches to **Rapid PVST+** (STP mode has to match across the block) and set DS1 as root and DS2 as backup root for VLAN 1:
   ```
   spanning-tree mode rapid-pvst
   spanning-tree vlan 1 root primary     ! DS1
   spanning-tree vlan 1 root secondary   ! DS2
   ```
4. Checked `show spanning-tree root` on AS1: the root was now DS1 on purpose, not by MAC address.

## 2. VLANs

VTP set to **transparent** so nothing gets overwritten by another switch's VLAN database. VLANs created by pasting the same block into all three switches:

```
vtp mode transparent
vlan 10
 name DataVLAN
vlan 11
 name VoiceVLAN
vlan 12
 name ServerVLAN
vlan 13
 name WlessVLAN
vlan 14
 name GuestVLAN
vlan 15
 name NetMgmtVLAN
vlan 222
 name ParkingLotVLAN
vlan 333
 name NativeVLAN
```

## 3. Trunks and the native VLAN

The inter-switch links were already EtherChannels ([EtherChannel](02-etherchannel.md)), so trunk settings go on the port-channel interfaces:

```
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 333
```

Right after changing the native VLAN on DS1, STP logged `Received BPDU with inconsistent peer vlan id 1 ... Blocking Port-channel1 on VLAN0333` and blocked the link. That's expected: the other end was still on native VLAN 1. Once the same change was made on the far end, the port unblocked. Native VLAN has to match on both ends.

## 4. Access ports and the parking lot

On AS1, every port got a purpose and a description, and everything unused went into VLAN 222 and was shut down:

```
interface range fa0/5-6
 description DATA-VOICE
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 11
interface range fa0/7-8
 description SERVER
 switchport mode access
 switchport access vlan 12
! fa0/9-10 Wless (13), fa0/11-12 Guest (14), fa0/13-14 NetMgmt (15)
interface range fa0/15-24 , g0/1-2
 description Parked
 switchport mode access
 switchport access vlan 222
 shutdown
```

Did the same on DS1 and DS2 for their unused ports (`g1/0/7-24` and the `g1/1/1-4` uplink module).

## 5. STP load balancing

Split the VLANs so each distribution switch is root for half and backup for the other half. Both uplinks from AS1 then carry traffic instead of one sitting blocked.

```
! DS1
spanning-tree mode rapid-pvst
spanning-tree vlan 1,10,11,12 root primary
spanning-tree vlan 13,14,15,222,333 root secondary

! DS2
spanning-tree mode rapid-pvst
spanning-tree vlan 13,14,15 root primary
spanning-tree vlan 1,10,11,12 root secondary

! AS1
spanning-tree mode rapid-pvst
```

`show spanning-tree vlan 10` on AS1 showed the uplink to DS1 forwarding. `show spanning-tree vlan 13` showed the uplink to DS2 forwarding.

## 6. Protect the edge and the root

```
! AS1: every access port skips listening/learning, and shuts if it ever hears a BPDU
spanning-tree portfast default
spanning-tree portfast bpduguard default

! DS1 and DS2: downlinks to AS1 refuse superior BPDUs
interface range g1/0/1-2
 spanning-tree guard root
interface port-channel 1
 spanning-tree guard root
```

Root guard only goes on links **toward the access layer**. Putting it on the DS1–DS2 link would block the legitimate backup root.

## Verification

```
show vlan brief
show interfaces trunk
show interfaces status
show spanning-tree summary
show spanning-tree vlan 10
show spanning-tree root
show spanning-tree inconsistentports
show interfaces status err-disabled
```

## Notes

- PortFast only belongs on ports facing end devices. BPDU Guard err-disables the port if a switch gets plugged in there. To recover: fix the cause, then `shutdown` / `no shutdown` the port.
- A port that root guard catches goes **root-inconsistent** (blocked) only while superior BPDUs keep arriving, then recovers on its own.
- Keep the STP root and the HSRP active router on the same switch for each VLAN, otherwise traffic takes an extra hop across the inter-switch link (see [Inter-VLAN routing and HSRP](03-intervlan-hsrp.md)).
