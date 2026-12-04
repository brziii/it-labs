# Cisco WLC setup and WLANs

## Hardware

Cisco 3504 Wireless LAN Controller (AireOS 8.10), Cisco Aironet lightweight APs, and a multilayer switch for VLANs, routing and DHCP. The controller was configured through its **web GUI**.

## What I built

1. Connected a laptop to the controller's **service port**, ran the **setup wizard** in the browser, created the admin account, and set the management interface.
2. Explored the GUI, then **factory-defaulted** the controller and set it up again.
3. Checked that the switch side was ready: VLANs, gateways, DHCP pools, a trunk to the WLC, and access ports for the APs.
4. Created **dynamic interfaces** so each WLAN goes out on its own VLAN.
5. Joined the APs to the controller and gave them names.
6. Created Employee and Guest WLANs and mapped each one to its interface.
7. Tuned **band settings**: data rates, 2.4 GHz vs 5 GHz, band select, and channel width.

| Network | VLAN | Subnet | Notes |
| --- | --- | --- | --- |
| Management | 10 | 10.10.10.0/24 | WLC and AP management |
| Employee | 11 | 10.10.11.0/24 | Corporate WLAN |
| Guest | 13 | 192.168.13.0/24 | Guest WLAN, internet only |

## Configuration (GUI)

| Task | Where in the WLC GUI |
| --- | --- |
| Dynamic interface | **CONTROLLER > Interfaces > New**: name, VLAN ID, then IP, mask, gateway, port number and DHCP server |
| WLAN | **WLANs > Create New > Go**: profile name and SSID. Then on **General**, set the status to Enabled and pick the interface |
| AP name and join status | **WIRELESS > All APs** > select the AP > **General** |
| 802.11 data rates | **WIRELESS > 802.11a/n/ac** (or **802.11b/g/n**) **> Network**: disable the radio network, change rates, enable it again |
| Band select | **WLANs** > select the WLAN > **Advanced > Client Band Select** |
| Channel width | **WIRELESS > 802.11a/n/ac > RRM > DCA**: channel width |
| Save | **Save Configuration** (top right) |

## Verification

- **MONITOR > Summary**: AP count, client count, and rogue summary.
- **WIRELESS > All APs**: every AP joined and operational.
- **MONITOR > Clients**: clients connected to the right WLAN and VLAN.

## Notes

- The service port is only for out-of-band management. It is not a data port and can't share a subnet with the management interface.
- An AP in local mode tunnels client traffic to the controller over CAPWAP, so its switch port is an access port. The controller's uplink is the trunk.
- Turning off the lowest 2.4 GHz data rates (1, 2, 5.5 Mbps) makes cells smaller and stops slow, far-away clients from using up airtime.
- Changes in the GUI aren't permanent until you click **Save Configuration**.
