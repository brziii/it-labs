# Project: Two-site FortiGate network with site-to-site VPN

## Brief

Using two physical FortiGate 60E firewalls (FortiOS 7.0), a managed switch and two PCs, build two separate sites. Connect them with a site-to-site IPsec VPN, either with or without VLANs. Then add remote access, port forwarding and security services as requested.

## Design

| | Site A (FW-A) | Site B (FW-B) |
| --- | --- | --- |
| LAN gateway | 10.10.1.254/24 | 10.10.2.254/24 |
| DHCP range | 10.10.1.1 – .100 | 10.10.2.1 – .100 |
| LAN interface | `internal2`, or VLAN interface `vlan10` on it | `internal2`, or VLAN interface `vlan20` on it |
| Inter-site link (`internal3`, role WAN) | 10.255.0.1/24 | 10.255.0.2/24 |
| Hosts | PC A | PC B and an Ubuntu web/SSH server VM |

```
PC A ── FW-A (10.10.1.254) ══ IPsec over 10.255.0.0/24 ══ FW-B (10.10.2.254) ── PC B, Ubuntu VM
```

## Build

### 1. Preparation
- Backed up both configs before starting (**admin menu > Configuration > Backup**).
- Internet baseline on each firewall: a default static route to `wan1` and a LAN-to-internet policy with NAT.

### 2. LAN on each firewall (two ways)
- **Without VLANs**: took `internal2` out of the built-in `internal` hardware switch, gave it the LAN IP, and turned on its DHCP server.
- **With VLANs**: left `internal2` with no IP and created a **VLAN sub-interface** on it. The switch had an access port for the PC and a tagged trunk port for the firewall.

### 3. Link between the firewalls
Set the hostnames and the `internal3` addresses (CLI), cabled the two firewalls together directly, and confirmed `execute ping` worked across the link before building the VPN.

### 4. Site-to-site IPsec
- **VPN > IPsec Wizard** on each side: Site to Site template, remote device FortiGate, no NAT between sites, remote gateway = the other firewall's `internal3` address, outgoing interface `internal3`, pre-shared key, and local and remote subnets.
- The wizard creates the phase 1/2 settings, address groups, static routes and the policies for both directions.
- Brought the tunnel up (**IPsec Tunnels > Bring Up > All Phase 2 Selectors**) and pinged PC to PC across it.

```
get vpn ipsec tunnel summary
diagnose vpn tunnel list name S2S
```

## Add-on services

| Service | What I built |
| --- | --- |
| **SSL VPN** | Local user, SSL-VPN listening on the LAN interface on a custom port, portal mapping (full access), and a policy from `ssl.root` **into the site-to-site tunnel**, so a remote user can reach the other site |
| **IPsec remote access** | Remote Access wizard for FortiClient: user group, client address range that doesn't overlap either site, split tunnelling off |
| **DNAT through the tunnel** | Virtual IPs on FW-A with port forwarding: one port to the Ubuntu web server on port 80, and another to its SSH on port 22. Policy LAN → tunnel with NAT off. Tested with a browser and `ssh -p` from PC A |
| **File filter** | Proxy-mode profile blocking PDF and ZIP over HTTP/FTP |
| **DNS filter** | Blocked FortiGuard categories and wildcard static domains, checked in the DNS Query logs |
| **Application control** | Blocked social media and video categories, plus specific app overrides |
| **Traffic shaping** | Shared shaper (max/guaranteed bandwidth) applied to one PC with a shaping policy. Measured with a speed test before and after |
| **Captive portal** | On the LAN interface, limited to a user group |
| **Internet through the tunnel** | Changed the phase 2 selectors and the policy destination to `0.0.0.0/0` so Site A's internet traffic leaves through Site B |
| **Block ping** | Deny policy for ICMP placed above the internet policy, with logging |

## Problems and fixes
- **PC stuck on 169.254.x.x**: the cause was always one of these: `internal2` still a member of the `internal` switch, the cable in the wrong switch port, DHCP not enabled, or the switch port set as access instead of trunk.
- **VIP error "conflicts with the External IP of another VIP"**: turning on port forwarding fixed it, because several VIPs can share one external IP when they use different ports.
- **DNAT showed the FortiGate login page**: the VIP or policy wasn't matching. Policy hit counts and a ping across the tunnel showed where traffic stopped.
- **Ubuntu VM got the wrong address**: VMware was bridged to the wrong NIC. It had to be bridged to the lab adapter only.

Related labs: [FortiGate firewall](01-fortigate.md), [Security profiles and DoS](02-fortigate-profiles-dos.md).
