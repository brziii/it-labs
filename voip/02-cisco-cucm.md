# Cisco Unified Communications Manager (CUCM)

Installed CUCM 12, registered softphones, a third-party SIP phone and two physical Cisco desk phones with video, then moved user management to Active Directory.

## 1. Install CUCM

1. Created a VM with **4 GB RAM**, a **160 GB** dynamically allocated disk and a **host-only** network adapter, and booted the CUCM 12 ISO.
2. Ran through the installer: static IP, DNS off, time zone, NTP, OS admin and application admin accounts, and **Publisher** as the first node.
3. Logged in to **Cisco Unified CM Administration** at `https://<cucm-ip>/ccmadmin`.

## 2. Add two CIPC phones

1. **Device → Phone → Add New** → type **Cisco IP Communicator** → **SIP**.
2. **Device Name**: `SEP` followed by the CIPC's MAC address (for example `SEPAAAABBBB0001`). This is how CUCM matches the phone to its config.
3. Device Pool **Default**, Phone Button Template **Standard CIPC SIP**, then **Save**.
4. Clicked **Line [1] – Add a new DN** and gave it a directory number (`2001`, then `2002` on the second phone).
5. In each CIPC: **Preferences → Network → TFTP server** = the CUCM IP. Both phones registered and could call each other.

## 3. Add a third-party SIP phone (3CX softphone)

A third-party SIP phone registers with a username and password, not by MAC address.

1. **Device → Phone → Add New → Third-party SIP Device (Basic)**:

   | Field | Value |
   | --- | --- |
   | MAC address | Any placeholder, e.g. `AAAABBBBCCCC` (not used for matching) |
   | Device Pool | Default |
   | Phone Button Template | Third-party SIP Device (Basic) |
   | Security Profile | Third-party SIP Device Basic – Standard SIP Non-Secure Profile |
   | SIP Profile | Standard SIP Profile |
   | Digest User | the end user the phone signs in as |

2. Added a DN on line 1.
3. In 3CX: **Extension** = the DN, **ID** = the digest user, **Password** = the digest password, **I am in the office – IP** = CUCM.
4. It **did not register**: the default profile doesn't ask for a password, so CUCM rejected it. To fix it:
   - **System → Security → Phone Security Profile** → copied *Third-party SIP Device Basic – Standard SIP Non-Secure Profile*, named it *Third-party SIP (Basic) with Digest Authentication*, ticked **Enable Digest Authentication**, saved.
   - Set the phone's **Device Security Profile** to the new profile, saved and reset the phone.
   - **User Management → End User** → the digest user → set **Digest Credentials** to the password used in 3CX.
5. Restarted 3CX. It registered, and I called a CIPC phone from it.

## 4. Manage users

### In the GUI

1. **User Management → End User → Add New**: created two admin users.
2. On each user, **Permissions Information → Add to User Group**:
   - User 1 → **Standard CCM Super Users** (full access).
   - User 2 → **Standard CCM Read Only**.
3. Logged in as each to confirm: user 1 could change other users' passwords and PINs, and user 2 could only view.

### In bulk with BAT

1. **Cisco Unified Serviceability → Tools → Service Activation** → the publisher → activated **Cisco Bulk Provisioning Service**.
2. **Bulk Administration → Upload/Download Files** → downloaded `bat.xlt`, opened it with macros enabled, filled two users on the **Users** tab and clicked **Export to BAT Format** (saved to `C:\XLSDataFiles\Users-<timestamp>.txt`).
3. **Bulk Administration → Users → User Template → Add New**: `Users_Template`, *Default Password to User ID*, locale English (US), group **Standard CCM End Users**.
4. **Upload/Download Files → Add New**: uploaded the file, target **Users**, transaction **Insert Users**.
5. **Bulk Administration → Users → Insert Users**: picked the file and the template, **Run Immediately**, **Submit**.
6. Checked the job in **Job Scheduler**, then confirmed both users appeared under **End User** and could sign in at `https://<cucm-ip>/ccmuser`.

## 5. Sync and authenticate users from Active Directory

### Prepare AD

1. Built a Windows Server VM in the same subnet as CUCM and promoted it to a domain controller for a new lab domain.
2. Created a service account for CUCM to read the directory (password never expires) and added it to **Administrators**.
3. Created an **EndUsers** OU and two test users in it. The OU is the search base, so only users in it sync to CUCM.

### LDAP sync

1. Service Activation → activated **Cisco DirSync**.
2. **System → LDAP → LDAP System**: ticked **Enable Synchronizing from LDAP Server**, type **Microsoft Active Directory**, user ID attribute **sAMAccountName**.
3. **System → LDAP → LDAP Directory → Add New**:

   | Field | Value |
   | --- | --- |
   | Manager DN | the service account (`svc-cucm@lab.example.com`) |
   | User search base | `ou=EndUsers,dc=lab,dc=example,dc=com` |
   | Server / port | DC IP, **389** (3268 for a global catalog) |
   | Attribute mappings | middleName, telephoneNumber, mail |

4. Saved and clicked **Perform Full Sync Now**. The AD users appeared under **End User** with an LDAP sync status, and the **Add New**/**Delete** options for them were gone: they're managed in AD now.
5. Added two more users in AD, ran another full sync, and they appeared too.

### LDAP authentication

1. **System → LDAP → LDAP Authentication**: ticked **Use LDAP Authentication for End Users**, same manager DN, search base the whole domain, DC IP and port.
2. The password field disappeared from synced users in CUCM.
3. Reset a user's password in ADUC, then logged in to CUCM: the old password failed and the new AD password worked.
4. Two synced users still couldn't sign in to the self-care page. Not an LDAP problem: they weren't in any CUCM group. Adding them to **Standard CCM End Users** fixed it.

## 6. Physical phones with video

Integrated a **Cisco CP-8845** and **CP-9971** and made a video call between them.

1. On a **PoE Catalyst 2960** (console over USB with `screen /dev/ttyUSB0`), put three ports in a lab VLAN: one for my PC's second NIC and two for the phones.
   ```
   vlan 50
   interface vlan 50
    ip address 10.0.50.254 255.255.255.0
   interface range fa0/1 - 3
    switchport mode access
    switchport access vlan 50
   ```
2. Gave the switch a DHCP pool with **option 150** pointing to CUCM, so the phones find their TFTP server:
   ```
   ip dhcp excluded-address 10.0.50.1 10.0.50.10
   ip dhcp excluded-address 10.0.50.110
   ip dhcp pool PHONES
    network 10.0.50.0 255.255.255.0
    option 150 ip 10.0.50.110
   ```
3. In VirtualBox, **bridged** the CUCM VM to the PC's second NIC (the one patched into the switch). The host then lost its path to CUCM, so I added a host route out that NIC: `sudo ip route add 10.0.50.110 dev <second-nic>`.
4. The phones would not register at first: they still trusted a previous CUCM's security file. **Settings → Reset All Settings** fixed one. The other needed a full factory reset (hold **#** at power-on, then press `123456789*0#`).
5. Added both phones in CUCM by MAC (`SEP<MAC>`), gave each a DN, and they registered.
6. Turned on video: **System → Enterprise Phone Configuration → Cisco Camera** enabled, and on the 9971 also turned on **Video Capabilities** in the phone's own settings.
7. Placed a video call between the two desk phones.

```
show vlan brief
show ip dhcp binding
show mac address-table
show ip arp
```

## Notes

| | CME | CUCM |
| --- | --- | --- |
| Runs on | An IOS router | Dedicated servers / VMs (cluster) |
| Scale | Small branch | Hundreds to thousands of phones |
| Management | CLI (plus a basic GUI) | Web admin, BAT, AXL APIs |
| Directory integration | Limited | Full LDAP sync and authentication |

- Cisco phones match by device name `SEP<MAC>`. Third-party SIP phones match by digest user.
- Once LDAP sync is on, synced users are changed in AD, not CUCM. PINs stay local.
- LDAP-synced users removed from AD show as inactive and are deleted after 24 hours, along with their local group memberships.
