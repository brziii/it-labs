# Cisco CME: turning a router into a PBX

## Lab layout

- A **Linux Mint** host running VirtualBox, with a bridge interface (`br0`) so the VMs and the emulated router share one network.
- An **emulated Cisco IOS router** on the Linux host running **Cisco Unified Communications Manager Express (CME)**.
- Two **Windows Server VMs**, each running the **Cisco IP Communicator (CIPC)** softphone.

## What I built

1. Built the virtual network and confirmed the router could reach the Linux host and both Windows VMs.
2. Set up the router as a TFTP and DHCP source for the phones (option 150).
3. Configured **telephony-service** so the router acts as the call-control PBX.
4. Registered both CIPC phones as **ephones**, gave each a **directory number (DN)**, and placed calls between them.
5. Configured **dial-peers** to route calls by number pattern.

## Key configuration

```
ip dhcp pool VOICE
 network 10.10.11.0 255.255.255.0
 default-router 10.10.11.1
 option 150 ip 10.10.11.1

telephony-service
 max-ephones 10
 max-dn 20
 ip source-address 10.10.11.1 port 2000
 create cnf-files

ephone-dn 1
 number 1001
 name Phone-1
ephone-dn 2
 number 1002
 name Phone-2

ephone 1
 mac-address aaaa.bbbb.0001
 type CIPC
 button 1:1
ephone 2
 mac-address aaaa.bbbb.0002
 type CIPC
 button 1:2
```

### Dial-peers

```
! Send 2xxx calls to another site's call agent over SIP
dial-peer voice 200 voip
 destination-pattern 2...
 session protocol sipv2
 session target ipv4:10.20.11.1
 codec g711ulaw

! Send 9 + number out a PSTN port
dial-peer voice 900 pots
 destination-pattern 9T
 port 0/0/0
```

## Verification

```
show ephone registered
show telephony-service ephone-dn
show dial-peer voice summary
debug voip dialpeer
```

## Notes

- **Inbound** dial-peer matching decides how the router treats a call that arrives. **Outbound** matching decides where it sends the call. The most specific `destination-pattern` wins (`.` = one digit, `T` = variable length).
- After changing ephone settings, run `create cnf-files` and restart or reset the phone so it picks up the new config.
