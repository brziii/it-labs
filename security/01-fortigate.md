# FortiGate next-generation firewall

A series of FortiGate labs, done on virtual FortiGates in GNS3 and on physical units.

## 1. Basic setup and CLI

- Set interface IPs, allowed management access (HTTPS, SSH, ping) and hostname from the CLI.
- Created administrator accounts with different profiles (full access vs. read-only) and trusted hosts.
- Basic tuning: timezone/NTP, idle timeout, admin ports, DNS.
- Backed up and restored the configuration.

```
config system interface
    edit "port3"
        set mode static
        set ip 192.168.10.99 255.255.255.0
        set allowaccess ping https ssh
    next
end
config system admin
    edit "auditor"
        set accprofile "prof_admin_readonly"
        set trusthost1 192.168.10.0 255.255.255.0
    next
end
```

## 2. Firewall policies, application control and traffic shaping

- Built LAN-to-WAN policies and saw that policies are checked **top-down, and the first match wins**. Moving a deny above an allow changes the result.
- Applied **application control** profiles to block or monitor app categories, and confirmed hits in the logs.
- Added a **traffic shaper** to limit bandwidth for a category.

## 3. NAT

- **Source NAT**: outbound policy NAT using the egress interface IP, and an IP pool.
- **Virtual IPs (destination NAT)**: published an internal server through a VIP and a matching inbound policy.
- **Port forwarding**: mapped an external port to an internal host and port.

```
config firewall vip
    edit "web-server"
        set extintf "port1"
        set extip 203.0.113.10
        set mappedip "192.168.10.20"
        set portforward enable
        set extport 8080
        set mappedport 80
    next
end
```

## 4. VPN

| Type | What I set up |
| --- | --- |
| IPsec remote access | Dial-up IPsec for remote clients with FortiClient |
| SSL VPN | Web mode and tunnel mode, user groups, split tunnelling |
| Site-to-site IPsec | Tunnel between two FortiGates with phase 1/phase 2 settings, static routes and policies in both directions |

Verified with `diagnose vpn tunnel list`, `get vpn ipsec tunnel summary`, and the IPsec monitor.

## 5. Captive portal

Required users to authenticate on an interface before getting access, using local user groups.

## 6. High availability

Two FortiGates in an **active-passive FGCP cluster**: group name and password, heartbeat interfaces, monitored interfaces, and priority. Tested failover by unplugging a monitored link and checking that sessions kept going.

```
config system ha
    set group-name "fgt-ha"
    set mode a-p
    set hbdev "port4" 50
    set monitor "port1" "port2"
    set priority 200
end
```

`get system ha status` and `diagnose sys ha checksum cluster` confirm the units are in sync.

## 7. Security profiles, DoS and VLANs

See [Security profiles and DoS](02-fortigate-profiles-dos.md).

## 8. VDOMs

Enabled **virtual domains** to split one FortiGate into separate firewalls, each with its own interfaces, routing and policies, and used an inter-VDOM link to route between them.

## 9. SD-WAN

Two WAN links (simulated with an OpenWrt router acting as two ISPs) added as **SD-WAN members** with their gateways. Created a **performance SLA** (health check) and SD-WAN rules to steer traffic. Unplugging one link moved traffic to the other.

## Notes

- Interface and policy names have to match exactly. Most "why isn't this working" moments were a policy in the wrong position or the wrong direction.
- `diagnose debug flow` is the best tool for answering "which policy is this traffic hitting and why is it dropped?"

