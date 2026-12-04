# Cisco CME: turning a router into a PBX

Built a small phone system from nothing: an emulated Cisco 7200 router running **Communications Manager Express (CME)**, two softphones registered to it, and outside calling through a SIP server.

## Lab layout

| Machine | Role | Address |
| --- | --- | --- |
| Linux Mint host (physical) | Runs VirtualBox | — |
| Mint VM | Runs the emulated router (Dynamips) | `10.0.5.2` |
| Router R1 (Cisco 7200, IOS 15.1) | CME call control and TFTP | `10.0.5.254` |
| Windows Server VM 1 | Cisco IP Communicator (CIPC) softphone | `10.0.5.3` |
| Windows Server VM 2 | CIPC softphone | `10.0.5.4` |

## 1. Build the virtual lab

1. Installed Linux Mint on a spare SSD and booted from it, then installed the kernel headers and VirtualBox:
   ```bash
   sudo apt install linux-headers-$(uname -r) virtualbox-qt
   ```
2. Created two **Windows Server 2019** VMs (4 GB RAM, 20 GB disk) and one **Mint 20** VM (4 GB RAM, 15 GB disk).
3. Put every VM on the same **host-only network** and set **Promiscuous Mode: Allow All** under Advanced. The router's virtual interface bridges through the Mint VM, so the VM's NIC has to accept frames for other MAC addresses.
4. On the Windows VMs: set the audio device to **Intel HD Audio**, started the **Windows Audio** service (CIPC won't run without it), installed CIPC, and turned off the firewall for testing.
5. Gave each VM a static IP and checked all three could ping each other.

## 2. Run the router on the Mint VM

1. Made the Mint VM's NIC part of a Linux bridge so a virtual router interface can join the same network. In `/etc/network/interfaces`:
   ```
   auto enp0s3
   iface enp0s3 inet manual

   auto br0
   iface br0 inet static
     bridge_ports enp0s3
     address 10.0.5.2
     netmask 255.255.255.0
     gateway 10.0.5.1
   ```
   Then `sudo apt install bridge-utils uml-utilities` and `sudo service networking restart`.
2. Installed **Dynamips** and put the C7200 IOS image in `~/router`.
3. Wrote a start script (`r1.sh`, `chmod +x`) that creates a tap interface, adds it to the bridge and boots the router with its console on TCP 2521:
   ```bash
   #!/bin/bash
   sudo ip tuntap add tap1 mode tap
   sudo brctl addif br0 tap1
   sudo ip link set tap1 up
   sudo dynamips -i 1 -X -p 0:C7200-IO-FE -s 0:0:tap:tap1 c7200-adventerprisek9-mz.151-4.M.bin -T 2521
   ```
4. Connected to the console with `telnet localhost 2521` and gave the router its address:
   ```
   interface FastEthernet0/0
    ip address 10.0.5.254 255.255.255.0
    no shutdown
   ```
5. Checked that both Windows VMs could ping the router.

## 3. Make the router a PBX

```
telephony-service
 max-ephones 10
 max-dn 20
 ip source-address 10.0.5.254 port 2000
 create cnf-files

ephone-dn 1
 number 1001
ephone-dn 2
 number 1002
```

`create cnf-files` builds the config files the phones download over TFTP when they boot.

## 4. Register the phones

1. In each CIPC: **Preferences → Network** → set the **TFTP server** to the router (`10.0.5.254`), and note the MAC address CIPC uses (shown under the network adapter setting).
2. On the router, created an ephone for each MAC and mapped a directory number to its first line button:
   ```
   ephone 1
    mac-address aaaa.bbbb.0001
    type CIPC
    button 1:1
   ephone 2
    mac-address aaaa.bbbb.0002
    type CIPC
    button 1:2
   ```
   In `button 1:2`, the first number is the button on the phone and the second is the `ephone-dn` tag. Giving both phones `1:1` would give them the same number.
3. Ran `restart all` under `telephony-service` so the phones re-downloaded their config.
4. Each phone showed its number, and I called 1001 ↔ 1002.

## 5. Call outside numbers through a SIP server

The goal: dial **9 + any number** on a CIPC phone and reach a remote Asterisk server over SIP.

```
voice service voip
 allow-connections sip to sip
 sip
  registrar server

sip-ua
 credentials username voipuser password <secret> realm asterisk
 authentication username voipuser password <secret>
 registrar ipv4:203.0.113.10 expires 3600

dial-peer voice 100 voip
 destination-pattern 9T
 session protocol sipv2
 session target ipv4:203.0.113.10
 dtmf-relay rtp-nte
 codec g711ulaw
 no vad

ip route 0.0.0.0 0.0.0.0 10.0.5.1
```

- `9T` matches 9 followed by any number of digits. `T` waits for the interdigit timeout (or `#`) before sending.
- `100` is just a tag. Any unused number works.
- The default route lets the router reach the SIP server outside the lab subnet.

Then dialled 9 + a number from a CIPC phone and the remote side answered.

## Verification and troubleshooting

```
show ephone registered
show telephony-service ephone-dn
show dial-peer voice summary
show sip-ua register status
debug voip dialpeer        ! which dial-peer matched and why
debug ccsip messages       ! the SIP INVITE / 401 / 200 OK exchange
debug voip ccapi inout     ! call setup and teardown
```

## Notes

- CME checks an **inbound** dial-peer when a call arrives and an **outbound** dial-peer to decide where to send it. The most specific `destination-pattern` wins (`.` = exactly one digit, `T` = any length).
- After changing ephone settings, run `create cnf-files` and reset the phone, or it keeps its old config.
- A `401 Unauthorized` in `debug ccsip messages` means the SIP server wants credentials, which is what the `sip-ua` credentials and authentication lines answer.
