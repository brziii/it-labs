# IT Labs

Hands-on labs in enterprise networking, wireless, security, Windows infrastructure, voice and messaging. Each write-up covers what I built, the key configuration, how I verified it, and the things that tripped me up or are worth remembering.

All addressing in these notes uses neutral example ranges (`10.10.0.0/16`, `192.168.10.0/24`, `2001:db8::/32`) rather than any real environment.

## Labs

Rows marked **Project** are larger end-to-end builds; they sit with the labs for the same topic.

| Area | Lab | Topics |
| --- | --- | --- |
| Switching & routing | [Campus switch block](switching/01-campus-switch-block.md) | VLANs, 802.1Q trunks, Rapid PVST+/MST, root placement, PortFast, BPDU Guard, Root Guard |
| | [EtherChannel](switching/02-etherchannel.md) | LACP, PAgP, static bundles, Layer 2 and Layer 3 port-channels |
| | [Inter-VLAN routing and HSRP](switching/03-intervlan-hsrp.md) | SVIs, first-hop redundancy for IPv4 and IPv6, aligning STP root with the HSRP active router |
| | [Static routing and NAT](switching/04-static-routing-nat.md) | Floating static routes, default routes, PAT to the internet |
| | [EIGRP and OSPF](switching/05-eigrp-ospf.md) | Named and classic EIGRP, OSPFv2/OSPFv3, passive interfaces, default-route injection, summarization |
| | [BGP at the internet edge](switching/06-bgp-edge.md) | eBGP to an upstream provider, dual-edge design, path control |
| | [Multicast](switching/07-multicast.md) | IGMP, PIM, sending a stream to receivers outside the source VLAN |
| | [Network management](switching/08-network-management.md) | DHCP reservations, TFTP config backups, management VLAN, dual-stack design |
| Wireless | [WLC setup and WLANs](wireless/01-wlc-setup.md) | Cisco 3504 WLC, dynamic interfaces, AP join, 2.4/5 GHz band settings |
| | [802.1X with AD CS and NPS](wireless/02-8021x-radius.md) | WPA2/WPA3-Enterprise, Enterprise Root CA, NPS as RADIUS, PEAP |
| | [Guest access and captive portal](wireless/03-guest-captive-portal.md) | Web authentication, Lobby Admin accounts, voice WLAN QoS |
| | [AP modes and FlexConnect](wireless/04-ap-modes-flexconnect.md) | Local, FlexConnect, Sniffer, SE-Connect and Bridge modes; AP Groups; controller failure test |
| | [RF management and site survey](wireless/05-rf-site-survey.md) | RRM, DCA/TPC, country codes, predictive heatmap survey |
| | [Client troubleshooting](wireless/06-client-troubleshooting.md) | Reproducing PSK and 802.1X failures, reading WLC client details and logs |
| Security | **Project:** [Two-site FortiGate network](security/00-project-fortigate-multisite.md) | Physical FortiGates, VLANs, site-to-site IPsec, SSL VPN, DNAT through the tunnel, security profiles, traffic shaping |
| | [FortiGate firewall](security/01-fortigate.md) | Policies, application control, traffic shaping, NAT/VIPs, IPsec/SSL/site-to-site VPN, captive portal, HA, VDOMs, SD-WAN |
| | [FortiGate security profiles and DoS](security/02-fortigate-profiles-dos.md) | File filter, DNS filter, DoS policies, VLANs |
| | [Wireless security testing](security/03-wireless-security-testing.md) | Monitor mode, deauthentication with and without PMF, WPA2 handshake capture, why WPA3 and 802.1X matter |
| Windows | **Project:** [Highly available file server](windows/00-project-ha-file-server.md) | Domain, DHCP, iSCSI storage, 2-node failover cluster, least-privilege SMB share, failover testing |
| | [AD DS, DNS and DHCP](windows/01-ad-dns-dhcp.md) | Hyper-V lab build, DCs, FSMO roles, OUs, GPO, Server Core, DNS forwarders, DHCP scopes |
| | [Hyper-V troubleshooting](windows/02-hyperv-troubleshooting.md) | VMMS and VM worker processes, killing a VM stuck in "Stopping" |
| | [Failover clustering](windows/03-failover-cluster.md) | iSCSI target, cluster validation, highly available file server, Cluster-Aware Updating |
| | [Storage Spaces Direct (HCI)](windows/04-storage-spaces-direct.md) | 3-node hyperconverged cluster with nested virtualization |
| | [WDS and MDT deployment](windows/05-wds-mdt.md) | PXE boot, deployment shares, task sequences, app injection |
| | [PowerShell administration](windows/06-powershell.md) | Help system, pipelines, modules, services, remoting, WinRM, execution policy |
| | [Hybrid identity with Entra ID](windows/07-hybrid-identity.md) | Entra Connect, sync, password writeback, pass-through auth, password protection |
| | [Azure Virtual Desktop](windows/08-azure-virtual-desktop.md) | Host pools, application groups, workspaces, RBAC, RDP properties |
| Voice | [Cisco CME](voip/01-cisco-cme.md) | Emulated 7200 router as a PBX, softphone registration, SIP dial-peers for outside calls |
| | [Cisco CUCM](voip/02-cisco-cucm.md) | CUCM 12 install, softphones, digest-auth SIP phone, BAT, AD sync and auth, physical phones with video |
| | [FreePBX / Asterisk](voip/03-freepbx-asterisk.md) | Extensions, softphones, SIP trunk, dial patterns |
| | [VoIP planning](voip/04-voip-planning.md) | Sizing bandwidth, PoE, QoS and voice VLANs for small and large offices |
| Messaging | **Project:** [Exchange messaging environment](messaging/00-project-exchange.md) | RRAS NAT router, AD, Exchange Server SE, department databases, archives, resources, certificates, internet mail |
| | [Exchange Server labs](messaging/01-exchange-server.md) | Install, databases, certificates, recipients, internet mail, connectors, anti-spam, archiving, public folders, backup, DAG |

## Tools used

GNS3 · Cisco Packet Tracer · Cisco IOS/IOS XE routers and switches · Cisco 3504 WLC and Aironet APs · FortiGate · Hyper-V · VirtualBox · Windows Server 2019/2022/2025 · Exchange Server SE · Microsoft Azure · Cisco CME and CUCM · FreePBX · Wireshark · Kali Linux · PowerShell
