# FortiGate security profiles, DoS policies and VLANs

Built on a physical FortiGate (FortiOS 7.4) and repeated on a virtual one in GNS3. All in the GUI except where noted.

## 1. Base policy

1. **Network → Static Routes → Create New**: default route out the WAN port.
2. **Policy & Objects → Firewall Policy → Create New**: `Internet`, from the internal port to WAN, all sources/destinations/services, NAT on.
3. FortiOS 7.4 hides the inspection-mode choice by default. Turned it back on in the CLI so policies can be switched to proxy mode:
   ```
   config system settings
       set gui-proxy-inspection enable
   end
   ```

## 2. Antivirus and file filter

1. **Security Profiles → AntiVirus → Create New**: `AV-Default`, inspecting HTTP, SMTP, IMAP, POP3 and FTP.
2. **Security Profiles → File Filter → Create New**: `Block-Files`, feature set **Proxy-based**, with one rule:

   | Field | Value |
   | --- | --- |
   | Name | Block-PDF-ZIP |
   | Protocols | HTTP, FTP |
   | File types | PDF, ZIP |
   | Direction | Any |
   | Action | Block |

3. Edited the `Internet` policy: **Inspection Mode → Proxy-based**, then turned on the AntiVirus and File Filter profiles. The file filter isn't offered on a flow-based policy.
4. **Test:** downloading a sample PDF over HTTP showed the FortiGate block page instead of the file, and the event appeared under **Log & Report → Security Events**.

## 3. DNS filter

1. **Security Profiles → DNS Filter → Create New**: `DNS-Block`.
   - **FortiGuard category filter**: Peer-to-Peer File Sharing and Internet Radio and TV → **Block**.
   - **Static domain filter**: `http.badssl.com` and wildcard `*.badssl.com` → **Block**.
2. Set the `Internet` policy back to **Flow-based** and turned on the DNS filter.
3. **Test:** browsing to `http.badssl.com` failed with the FortiGate DNS block page. The query showed in **Log & Report → DNS Query** (on some builds it's under **Security Events** instead).

## 4. DoS prevention

Lab layout: a Kali Linux VM on the FortiGate's internal port (`10.0.0.0/24`, firewall at `10.0.0.99` with ping/HTTP/HTTPS admin access allowed). Isolated from any real network.

1. **Baseline attack:** ran a UDP flood at the firewall's IP on port 80 from Kali with the *pentmenu* script (**DoS → UDP Flood**).
2. **Policy & Objects → IPv4 DoS Policy → Create New**:

   | Field | Value |
   | --- | --- |
   | Incoming interface | internal |
   | Source / destination / service | all / all / ALL |
   | L3 anomalies | Status on, Logging on, Action **Block** |
   | L4 anomalies | Status on, Logging on, Action **Block** |

3. Re-ran the flood. The drops appeared under **Log & Report → Anomaly**.
4. Deleted that policy and built a tighter one in the CLI just for ICMP floods, with the attacker quarantined for two minutes:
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
                   set quarantine attacker
                   set quarantine-expiry 2m
                   set threshold 10
               next
           end
       next
   end
   ```
5. **Test** from Kali: `sudo ping -c 200 -i 0.01 10.0.0.99`. Replies stopped after about 10 packets once the threshold tripped, and Kali stayed blocked until the quarantine expired.

## 5. VLANs with different profiles

### In GNS3

1. Set up the lab switch with ports 1 and 2 as access ports in **VLAN 10** and **VLAN 20**, and port 0 as an **802.1Q trunk** to the FortiGate.
2. **Network → Interfaces → Create New → Interface**, type **VLAN**, on the trunk port:

   | Interface | VLAN ID | Address | Extras |
   | --- | --- | --- | --- |
   | `vlan10` | 10 | `10.0.10.1/24` | DHCP server, ping/HTTP/HTTPS |
   | `vlan20` | 20 | `10.0.20.1/24` | DHCP server, ping/HTTP/HTTPS |

3. One internet policy per VLAN with different profiles:
   - **VLAN 20**: Application Control profile blocking **YouTube** and the **Social Media** category.
   - **VLAN 10**: the PDF/ZIP file filter (proxy mode).
4. **Test:** a host on VLAN 20 couldn't load YouTube, and a host on VLAN 10 couldn't download the PDF. Both sets of blocks showed in **Log & Report → Application Control** and **Security Events**.

### On hardware

With a partner, we rebuilt this on a real FortiGate and switch:
1. Plugged each PC into an access port in our assigned VLAN. The switch-to-FortiGate trunk carried all the VLANs.
2. Checked our VLAN was allowed on the trunk and that the access port was in the right VLAN.
3. On the FortiGate, created a VLAN interface for our VLAN ID with a `/24` gateway address, DHCP server on, and ping/HTTP/HTTPS allowed.
4. The PC got its address, mask, gateway and DNS from the FortiGate. The per-VLAN profiles behaved the same as in the virtual lab.

## Notes

- Flow-based inspection is faster. Proxy-based inspection buffers the whole file and is required for some features, like this file filter.
- DoS policies are checked **before** firewall policies, so flood traffic is dropped before it uses session table space.
- Thresholds are per second. 10 packets/sec for ICMP is deliberately low for a demo, and a real network needs a baseline first.
