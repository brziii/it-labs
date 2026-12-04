# FortiGate security profiles, DoS policies and VLANs

## Security profiles

| Profile | What I configured | How I tested |
| --- | --- | --- |
| File filter | Blocked PDF and ZIP downloads over HTTP/FTP. Requires a **proxy-mode** policy | Tried to download a PDF and got the block page, which appeared in the logs |
| DNS filter | Blocked FortiGuard categories (peer-to-peer, streaming) and specific domains with wildcards | Browsed to a blocked domain, then checked **Log & Report > DNS Query** |
| Web filter / app control | Category blocking on the internet policy | Security events log |

## DoS prevention

Used a Kali Linux VM to send **UDP and ICMP floods** at the firewall in an isolated lab network, then added **DoS policies** to detect and block them.

```
config firewall DoS-policy
    edit 1
        set interface "internal"
        set srcaddr "all"
        set dstaddr "all"
        set service "ALL"
        config anomaly
            edit "icmp_flood"
                set status enable
                set log enable
                set action block
                set threshold 250
            next
            edit "udp_flood"
                set status enable
                set log enable
                set action block
            next
        end
    next
end
```

Results showed up under **Log & Report > Anomaly**.

## VLANs with security profiles

Created VLAN sub-interfaces on one physical port, a policy for each VLAN, and different security profiles for each segment (for example stricter filtering on guest). Tested on virtual and physical FortiGates.

```
config system interface
    edit "vlan20"
        set vdom "root"
        set interface "port2"
        set vlanid 20
        set ip 192.168.20.1 255.255.255.0
        set allowaccess ping
    next
end
```

## Notes

- Flow-based inspection is faster. Proxy-based inspection does fuller checking and is needed for some features, such as this file filter.
- DoS policies are checked **before** firewall policies, so they drop flood traffic early.
