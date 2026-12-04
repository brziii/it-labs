# Network management and dual-stack design

## What I built

1. **Addressing plan**: split a /16 (IPv4) and a /48 (IPv6) into four blocks for four sites, then into per-VLAN subnets, keeping the third octet and the IPv6 subnet ID aligned so they are easy to read.
2. **Data-center build**: a data-center edge router with an onboard switch module, a router acting as an IPv4/IPv6 DHCP server, and a Windows server as a second DHCP server.
3. **Management station**: gave the management PC a permanent address with a DHCP reservation tied to its client identifier.
4. **Config backups**: ran a TFTP server on the management PC and backed up the running configs of the core, data-center and server routers.
5. **Management VLAN hardening**: redundant IPv4 and IPv6 gateways for the management VLAN, MST, and STP root aligned with the FHRP active router.

## Key configuration

```
! DHCP reservation for the management PC
ip dhcp excluded-address 10.10.192.1 10.10.192.20
ip dhcp pool DC
 network 10.10.192.0 255.255.255.0
 default-router 10.10.192.254
ip dhcp pool MGMT-PC
 host 10.10.192.100 255.255.255.0
 client-identifier 01xx.xxxx.xxxx.xx
 default-router 10.10.192.254

! Back up a router to TFTP
ip tftp source-interface g0/0/1
copy running-config tftp://10.10.192.100/cr1-confg
```

## Verification

```
show ip dhcp binding
show ip dhcp pool
show ipv6 dhcp binding
```

## Notes

- To move a PC from a dynamic lease to a reservation: disable its NIC, `clear ip dhcp binding`, add the host pool, then re-enable the NIC.
- One backup kept failing. The fix was on both ends: setting `ip tftp source-interface` on the router to the interface facing the management network, and adding a static route on the multi-homed management PC (`route add`, run as administrator) so replies went back out the correct NIC.
