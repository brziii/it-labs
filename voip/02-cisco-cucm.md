# Cisco Unified Communications Manager (CUCM)

## What I built

1. **Installed CUCM 12** as a VM (4 GB RAM, 160 GB thin disk, host-only network) and logged in to the admin GUI.
2. **Added two CIPC phones** with device names `SEP<MAC>`, gave each a directory number, and called between them.
3. **Added a third-party SIP phone**, set up a digest-auth user for it, and registered a softphone with those credentials.
4. **User management**:
   - Created two administrators in the GUI: one with full access and one read-only, using access control groups.
   - Added users in bulk with the **Bulk Administration Tool (BAT)** from a CSV template.
5. **LDAP integration with Windows AD**:
   - Turned on the Cisco DirSync service and set up an LDAP directory to **sync users** from an AD OU.
   - Turned on **LDAP authentication** so users sign in with their AD passwords.

## Notes

| | CME | CUCM |
| --- | --- | --- |
| Runs on | An IOS router | Dedicated servers / VMs (cluster) |
| Scale | Small branch | Hundreds to thousands of phones |
| Management | CLI (plus a basic GUI) | Web admin, BAT, AXL APIs |
| Directory integration | Limited | Full LDAP sync and authentication |

- Third-party SIP phones don't register by MAC address. CUCM matches them by the digest username, so the MAC field can be a placeholder.
- Once LDAP sync is on, synced users can't be edited in CUCM. Changes are made in AD and come across on the next sync.
