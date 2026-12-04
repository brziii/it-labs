# FortiGate security profiles, DoS policies and VLANs

## Security profiles (GUI)

| Profile | What I configured | How I tested |
| --- | --- | --- |
| File filter | **Security Profiles > File Filter**: blocked PDF and ZIP downloads over HTTP/FTP. Requires a **proxy-mode** policy | Tried to download a PDF and got the block page, which appeared in the logs |
| DNS filter | **Security Profiles > DNS Filter**: blocked FortiGuard categories (peer-to-peer, streaming) and specific domains with wildcards | Browsed to a blocked domain, then checked **Log & Report > DNS Query** |

Each profile was applied to the internet policy in **Policy & Objects > Firewall Policy**.

## DoS prevention

Used a Kali Linux VM to send **UDP and ICMP floods** at the firewall in an isolated lab network, then added **DoS policies** to detect and block them.

- **GUI, Policy & Objects > DoS Policy**: incoming interface, all sources and destinations, with **L3 and L4 anomalies** set to log and block.
- **CLI**: built a second policy just for ICMP floods with a custom threshold.

```
config firewall DoS-policy
    edit 2
        set interface "internal"
        set srcaddr "all"
        set dstaddr "all"
        set service "ALL"
        config anomaly
            edit "icmp_flood"
                set status enable
                set log enable
                set action block
                set threshold 10
            next
        end
    next
end
```

Results showed up under **Log & Report > Anomaly**.

## VLANs with security profiles

In **Network > Interfaces > Create New > Interface**, created VLAN sub-interfaces on one physical port. Then created a firewall policy for each VLAN with different security profiles for each segment (for example stricter filtering on guest). Tested on virtual and physical FortiGates.

## Notes

- Flow-based inspection is faster. Proxy-based inspection does fuller checking and is needed for some features, such as this file filter.
- DoS policies are checked **before** firewall policies, so they drop flood traffic early.
