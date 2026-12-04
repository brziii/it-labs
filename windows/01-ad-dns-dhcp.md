# Windows Server domain build: AD DS, DNS and DHCP

The base environment the other Windows labs build on, all virtualized on a Hyper-V host.

## Lab layout

| VM | OS | Role |
| --- | --- | --- |
| DC01 | Windows Server 2022 (Desktop Experience) | First domain controller, DNS, DHCP, NTP source |
| DC02 | Windows Server 2022 Core | Second domain controller, managed with `sconfig` and PowerShell |
| PC01 | Windows 11 | Domain-joined client |

## What I built

**Hyper-V host**
- Created internal and external virtual switches, and set default locations for virtual disks and VM files.
- Chose Generation 2 VMs (UEFI, Secure Boot, boots from SCSI) over Generation 1 wherever the guest OS supports it.
- Used dynamic memory for lightly loaded VMs. Domain controllers got fixed memory.
- Left Integration Services enabled, but turned off time sync for the DCs so the domain gets its time from the PDC emulator and not the host.

**Active Directory**
- Promoted DC01 into a new forest and set up Sites and Services.
- Built an OU structure and moved users, groups and computers into it.
- Secured the built-in Administrator: renamed it, created a separate named admin account, and kept daily accounts unprivileged.
- Linked GPOs to OUs and confirmed they applied on PC01.
- Promoted DC02 (Server Core), **transferred FSMO roles** to it and back, went through when you would **seize** roles instead, and then **demoted** DC02 cleanly.
- Set the PDC emulator to sync with an external NTP source.

**DNS**
- DNS points at the DC's own IP for the primary server and at the other DC for the secondary. 127.0.0.1 is only used as a last entry.
- Added **forwarders** for external lookups.

**DHCP**
- Authorized DHCP in AD, created a scope with exclusions for static devices, and set scope options 003 (router), 006 (DNS servers) and 015 (DNS domain name).

## Key commands

```powershell
# Server Core: rename, set IP, join the domain
sconfig

# Promote a new forest
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "corp.example.lab"

# FSMO roles
netdom query fsmo
Move-ADDirectoryServerOperationMasterRole -Identity DC02 -OperationMasterRole PDCEmulator,RIDMaster,InfrastructureMaster
# Seize only when the old role holder is gone for good
Move-ADDirectoryServerOperationMasterRole -Identity DC02 -OperationMasterRole SchemaMaster -Force

# PDC emulator time source
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:yes /update

# DHCP
Add-DhcpServerInDC -DnsName dc01.corp.example.lab
Add-DhcpServerv4Scope -Name "Clients" -StartRange 10.10.1.100 -EndRange 10.10.1.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.10.1.0 -Router 10.10.1.254 -DnsServer 10.10.1.1 -DnsDomain corp.example.lab
```

## Verification

`dcdiag`, `repadmin /replsummary`, `gpresult /r` on the client, `nslookup`, and `Get-DhcpServerv4Lease`.
