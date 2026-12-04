# FortiGate next-generation firewall

A series of FortiGate labs on virtual FortiGates in GNS3 and on physical units. Almost everything was set up in the **web GUI**. The CLI was used for the first lab and for a few settings that are only available, or quicker, there.

## 1. Basic setup and CLI

- **CLI**: explored `get`, `show`, `execute`, `?` and Tab completion, and set an interface IP and management access.
- **GUI, System > Admin Profiles**: created a custom profile.
- **GUI, System > Administrators**: created admin accounts with different profiles (full access vs read-only) and **trusted hosts**.
- Basic tuning: hostname, timezone/NTP, idle timeout, admin ports.
- **GUI**, admin menu (top right) **> Configuration > Backup / Restore**: backed up and restored the configuration.

```
config system interface
    edit "port3"
        set mode static
        set ip 192.168.10.99 255.255.255.0
        set allowaccess ping https ssh
    next
end
```

## 2. Firewall policies, application control and traffic shaping

- **Policy & Objects > Firewall Policy**: built LAN-to-WAN policies. Policies are checked **top-down, and the first match wins**. Dragging a deny above an allow changes the result.
- **Security Profiles > Application Control**: blocked or monitored app categories, applied the profile to a policy, and confirmed hits in **Log & Report**.
- **Policy & Objects > Traffic Shaping**: created a shaper and a shaping policy to limit bandwidth for a category.

## 3. NAT

- **Source NAT**: turned on NAT in the outbound policy (using the outgoing interface address), and created an **IP Pool** in **Policy & Objects > IP Pools**.
- **Virtual IPs**: in **Policy & Objects > Virtual IPs**, published an internal server (external IP to mapped internal IP) and allowed it with an inbound policy.
- **Port forwarding**: a VIP with port forwarding enabled, mapping an external port to an internal host and port.

## 4. VPN

| Type | What I set up (GUI) |
| --- | --- |
| IPsec remote access | **VPN > IPsec Wizard**, Remote Access template for FortiClient users |
| SSL VPN | **VPN > SSL-VPN Portals / Settings**: web mode and tunnel mode, user groups, split tunnelling |
| Site-to-site IPsec | **VPN > IPsec Wizard**, Site to Site template between two FortiGates. The wizard creates the phase 1/phase 2 settings, routes and policies in both directions |

Verified in **Dashboard > Network > IPsec** (tunnel up/down) and by testing traffic through each tunnel.

## 5. Captive portal

On a physical FortiGate: in **Network > Interfaces** > interface > **Security mode: Captive Portal**, required users in a local **user group** to sign in before getting access.

## 6. High availability

In **System > HA**, set up two FortiGates as an **active-passive cluster**: group name and password, heartbeat interfaces, monitored interfaces, and device priority. Tested failover by unplugging a monitored link, and checked cluster status and sync on the HA page.

## 7. Security profiles, DoS and VLANs

See [Security profiles and DoS](02-fortigate-profiles-dos.md).

## 8. VDOMs

Turned on **virtual domains** to split one FortiGate into separate firewalls, each with its own interfaces, routing and policies, then managed each VDOM from the GUI.

## 9. SD-WAN

Two WAN links (simulated with an OpenWrt router acting as two ISPs):

1. **Network > Interfaces**: set up both WAN ports.
2. **Network > SD-WAN**: added both as **SD-WAN members** with their gateways.
3. **Network > Performance SLA**: created a health check.
4. Added **SD-WAN rules** to steer traffic, and a policy allowing LAN to the SD-WAN zone.
5. Unplugged one link and watched traffic move to the other.

## Notes

- Most "why isn't this working" moments were a policy in the wrong position or the wrong direction.
- In **Policy & Objects**, the policy's hit counter and the **Forward Traffic** log quickly show whether traffic is hitting the policy you expect.
