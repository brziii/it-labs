# Cisco WLC setup and WLANs

## Hardware

Cisco 3504 Wireless LAN Controller (AireOS 8.10), Cisco Aironet lightweight APs, and a multilayer switch for VLANs, routing and DHCP.

## What I built

1. Ran the controller's setup wizard from the service port, created the admin account, set the management interface, and then factory-defaulted it and rebuilt it from the CLI.
2. Built the VLANs on the switch: SVIs as gateways, DHCP pools, and a trunk to the WLC.
3. Created **dynamic interfaces** on the WLC so each WLAN goes out on its own VLAN.
4. Joined the APs to the controller (DHCP option 43 / same subnet discovery) and named them.
5. Created Employee and Guest WLANs and mapped each one to its interface.
6. Tuned **band settings**: data rates, 2.4 GHz vs 5 GHz, band select, and channel width.

| Network | VLAN | Subnet | Notes |
| --- | --- | --- | --- |
| Management | 10 | 10.10.10.0/24 | WLC and AP management |
| Employee | 11 | 10.10.11.0/24 | Corporate WLAN |
| Guest | 13 | 192.168.13.0/24 | Guest WLAN, internet only |

## Key configuration

Switch side:

```
vlan 10,11,13
interface vlan 11
 ip address 10.10.11.1 255.255.255.0
ip dhcp pool EMPLOYEE
 network 10.10.11.0 255.255.255.0
 default-router 10.10.11.1
interface g1/0/1
 description Uplink to WLC
 switchport mode trunk
 switchport trunk allowed vlan 10,11,13
interface g1/0/2
 description AP (local mode)
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
```

WLC CLI:

```
config interface create employee 11
config interface address dynamic-interface employee 10.10.11.2 255.255.255.0 10.10.11.1
config interface port employee 1
config interface dhcp dynamic-interface employee primary 10.10.11.1
config wlan create 1 Employee Employee
config wlan interface 1 employee
config wlan enable 1
save config
```

## Verification

```
show interface summary
show wlan summary
show ap summary
show client summary
```

## Notes

- The service port is only for out-of-band management. It is not a data port and can't share a subnet with the management interface.
- An AP in local mode tunnels client traffic to the controller over CAPWAP, so its switch port is an access port. The controller's uplink is the trunk.
- Turning off the lowest 2.4 GHz data rates (1, 2, 5.5 Mbps) makes cells smaller and stops slow, far-away clients from using up airtime.
