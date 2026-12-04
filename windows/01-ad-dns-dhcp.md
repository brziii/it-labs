# Windows Server domain build: AD DS, DNS and DHCP

The base environment the other Windows labs build on: a Hyper-V host, two domain controllers (one with a GUI, one Server Core), a Windows 11 client, DNS, DHCP and domain time.

| VM | OS | Address | Role |
| --- | --- | --- | --- |
| DC01 | Windows Server 2025 (Desktop Experience) | `10.0.0.1` | First DC, DNS, DHCP |
| DC02 | Windows Server 2025 **Core** | `10.0.0.2` | Second DC (temporary) |
| PC01 | Windows 11 | DHCP | Domain-joined client |

Gateway for the lab network: `10.0.0.254`.

## 1. Hyper-V host

1. Installed the **Hyper-V** role from Server Manager (live migration off) and rebooted.
2. **Hyper-V Settings**:
   - Default folder for virtual disks and VM config files → `C:\VirtualDisks`.
   - Enhanced session mode: the policy checkbox was greyed out in the GUI, so I turned it on with `Set-VMHost -EnableEnhancedSessionMode $true` and confirmed it in the settings.
3. **Virtual Switch Manager**: created **External** (bound to the physical NIC, shared with the host), **Internal** (VMs + host) and **Private** (VMs only) switches. Creating an external switch adds a new vEthernet adapter on the host, and the physical NIC loses its IPv4 settings to it.

## 2. DC01

### VM settings
- **Generation 2** (UEFI, Secure Boot, boots from SCSI).
- **4096 MB fixed memory**, with dynamic memory off. Domain controllers and database servers (SQL, Exchange) shouldn't have memory taken away from them.
- 2 vCPUs, 60 GB dynamically expanding VHDX, internal switch.
- **Integration Services**: guest services on, **time synchronization off**, so the domain takes its time from the PDC emulator and not the host.

Gen 2 VMs boot from the ISO only if you press a key in time. The first boot dropped to a "no operating system" screen, so I used **Action → Reset** and pressed a key straight away.

### OS and network
1. Installed Windows Server 2025 Datacenter (Desktop Experience).
2. **Renamed it to DC01 before adding any roles.** Renaming a DC after promotion is painful.
3. Static IP `10.0.0.1/24`, gateway `10.0.0.254`. DNS was left blank, because the DNS role sets it during promotion.
4. Temporarily added a second NIC on the external switch to get internet for Windows Update, then removed it.

### Active Directory
1. **Add Roles and Features → Active Directory Domain Services**, then the flag in Server Manager → **Promote this server to a domain controller → Add a new forest** (`corp.example.lab`), with a DSRM password and the rest left at defaults.
2. **Sites and Services**: renamed `Default-First-Site-Name` to `Main-Site` and added subnet `10.0.0.0/24` to it, so clients find their nearest DC by subnet.
3. **Users and Computers**:
   - Turned on **View → Advanced Features**, which adds tabs like *Attribute Editor* and *Object*.
   - Copied the built-in Administrator to make a personal admin account (`admin-<initials>`), with password expiry left on.
   - Created **Disabled Users** and **Labs** OUs, and a standard test user in Labs.

### Lock down the built-in Administrator with a GPO
**Group Policy Management** → new GPO linked to the domain → *Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → User Rights Assignment*:
- **Deny access to this computer from the network** → built-in Administrator.
- **Deny log on through Remote Desktop Services** → built-in Administrator.

The well-known account can still be used at a console in an emergency, but can't be used to sign in remotely.

### DHCP
1. Added the **DHCP Server** role, then **Complete DHCP configuration → Authorize** with the new admin account. When authorization didn't stick the first time, I right-clicked the server in the DHCP console → **Authorize** and refreshed.
2. **IPv4 → New Scope**: `10.0.0.200`–`10.0.0.250`, mask `/24`, router `10.0.0.254`.
3. Checked the scope options: **003 Router**, **006 DNS Servers** and **015 DNS Domain Name** were all there. The last two were filled automatically because DHCP is on a DC.

### DNS
DNS Manager → DC01 → **Properties**:
- **Interfaces**: listen only on `10.0.0.1` (not on the temporary internet NIC or IPv6 link-local).
- **Forwarders**: removed the defaults and added two public resolvers for internet names.

## 3. DC02 on Server Core

Same VM settings as DC01, but installed the **Datacenter** edition without Desktop Experience. Everything was done in `sconfig` and PowerShell:

1. `sconfig` **2**: renamed to DC02 and restarted.
2. **8 → 1 → 1 → S**: static IP `10.0.0.2/24`, gateway `10.0.0.254`. Then **8 → 1 → 2**: DNS `10.0.0.1`.
3. **1 → D**: joined `corp.example.lab` with the admin account and restarted.
4. Exited to PowerShell and promoted it:
   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   Install-ADDSDomainController -DomainName "corp.example.lab" -InstallDns `
       -SiteName "Main-Site" -Credential (Get-Credential) -Force
   ```

## 4. PC01

1. Created the VM, and before first boot turned on **Security → Trusted Platform Module** (Windows 11 won't install without TPM) and set 2 vCPUs.
2. Installed Windows 11 (Education, no product key), renamed it to PC01, and joined the domain.
3. Signed in with a domain account and ran `gpresult /r`: the Administrator lockdown GPO was listed under applied policies.

## 5. FSMO roles: transfer, then seize

1. `netdom query fsmo`: all five roles were on DC01.
2. Before moving a role, checked DC01 could reach DC02:
   - Ping failed one way, because Core's firewall blocks ICMP. Fixed on DC02: `netsh advfirewall firewall add rule name="Allow ICMPv4-In" protocol=icmpv4:any,any dir=in action=allow`.
   - `Test-NetConnection dc02 -Port 135` to confirm RPC was open.
3. **Transfer** (both DCs online):
   ```
   ntdsutil
   roles
   connections
   connect to server DC02
   quit
   transfer pdc
   ```
   `netdom query fsmo` then showed the PDC emulator on DC02.
4. **Seize** (pretend DC02 died for good): shut DC02 down, confirmed it no longer answered ping, then on DC01:
   ```
   ntdsutil
   roles
   connections
   connect to server DC01
   quit
   seize pdc
   ```
   `ntdsutil` tries a normal transfer first, fails because DC02 is gone, then seizes. `netdom query fsmo` showed the PDC back on DC01.

## 6. Domain time

On the PDC emulator (DC01):

```
net stop w32time
w32tm /config /syncfromflags:manual /manualpeerlist:"pool.ntp.org"
w32tm /config /reliable:YES
net start w32time
w32tm /resync
w32tm /query /status
```

On PC01, `w32tm /query /status` first showed **VM IC Time Synchronization Provider**: the Hyper-V time service was still on for that VM. After turning it off in the VM's Integration Services, `net stop w32time && net start w32time` and `w32tm /resync /rediscover`, the source became DC01.

## 7. Clean up DC02

1. Confirmed all FSMO roles were on DC01.
2. Demoted DC02 from PowerShell: `Uninstall-ADDSDomainController` (it asks for a new local Administrator password).
3. Where demotion left traces: removed DC02 as a global catalog in Sites and Services and as a name server in DNS.
4. Deleted the VM in Hyper-V. **Deleting a VM doesn't delete its VHDX**, so I removed the disk from `C:\VirtualDisks` by hand.

## Verification

```powershell
dcdiag /q
repadmin /replsummary
netdom query fsmo
Get-DhcpServerv4Scope; Get-DhcpServerv4Lease -ScopeId 10.0.0.0
nslookup corp.example.lab
gpresult /r          # on PC01
w32tm /query /source # on PC01
```

## Notes

- **Internal vs private switch:** an internal switch includes the host, and a private switch is VM-to-VM only.
- A DC's DNS should point at itself by its real IP (and at a partner DC as secondary). `127.0.0.1` works but is best kept as the last entry only.
- Kerberos fails when clocks drift more than **5 minutes**, which is why time follows the PDC emulator and not the hypervisor.
- **Transfer** when the old role holder is healthy. **Seize** only when it's never coming back, and then never bring that DC back online.
