# Network management and dual-stack design

## Goal

Plan addressing for a multi-site network, then give a management PC in the data center a permanent address and use it to back up router configs over TFTP.

## 1. Addressing plan

- Major networks: `10.10.0.0/16` and `2001:db8:10::/48`.
- Split each into four equal blocks for four sites (`/18` for IPv4, `/50` for IPv6), then into per-VLAN `/24` and `/64` subnets.
- Kept the IPv4 third octet and the IPv6 subnet ID aligned (VLAN 192 → `10.10.192.0/24` and `2001:db8:10:c0::/64`, since 192 = `0xC0`), so either address tells you the VLAN.

## 2. Data-center DHCP

The data-center router was already routing to the core (CR1). I checked the server router could ping CR1's simulated internet address (`2.2.2.2`, `2001:db8:2:2::2`), then configured DHCP for the data-center VLAN.

```
! Hand out .20–.50 only
ip dhcp excluded-address 10.10.192.1 10.10.192.19
ip dhcp excluded-address 10.10.192.51 10.10.192.254
ip dhcp pool LOCAL
 network 10.10.192.0 255.255.255.0
 default-router 10.10.192.254

! Stateless DHCPv6 options for SLAAC clients
ipv6 dhcp pool LOCAL6
 domain-name lab.example
 dns-server 2001:db8:1:1::1
```

## 3. Permanent address for the management PC

1. Let the PC get a normal lease, then ran `show ip dhcp binding` on the router to find its address and **client identifier** (`01` + its MAC).
2. Disabled the PC's lab NIC and removed the lease: `clear ip dhcp binding <address>`.
3. Created a host pool for it:
   ```
   ip dhcp pool MGMT-PC
    host 10.10.192.100 255.255.255.0
    client-identifier 01xx.xxxx.xxxx.xx
    default-router 10.10.192.254
   ```
4. Re-enabled the NIC. It came back as `10.10.192.100` and kept that address after every renew.

## 4. TFTP config backups

1. Unzipped a TFTP server (Tftpd64) into a folder on the PC, started it, and allowed it through Windows Firewall.
2. From each router:
   ```
   copy running-config tftp://10.10.192.100/dce-r2-confg
   ```
3. The data-center and server routers backed up first try. **CR1 failed.** Two things were wrong:
   - CR1 sourced TFTP from an interface the PC couldn't reply to. Fixed with `ip tftp source-interface <interface facing the data center>`.
   - The PC has several NICs, and its default gateway pointed out a different network, so replies to CR1 left the wrong NIC. Fixed with a static route in an admin command prompt:
     ```
     route add 10.10.0.0 mask 255.255.0.0 10.10.192.254
     ```
4. Re-ran the copy from CR1 and all three backups were in the TFTP folder.

## Verification

```
show ip dhcp binding
show ip dhcp pool
show ipv6 dhcp pool
show running-config | include tftp
```

On the PC: `ipconfig /all` (address and lease) and `route print` (which NIC traffic uses).

## Notes

- DHCP reservations on IOS match on **client identifier**, not raw MAC, for most Windows clients. Copy it straight from `show ip dhcp binding`.
- With a multi-homed PC, "the router can't reach the PC" is often really "the PC is answering out the wrong NIC". Check `route print` before blaming the router.
