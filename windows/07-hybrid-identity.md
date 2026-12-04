# Hybrid identity: on-prem AD with Microsoft Entra ID

## What I built

1. In Azure: added a **custom domain** to the Entra tenant and created a dedicated **Global Administrator** account for the sync setup.
2. Installed **Microsoft Entra Connect** on a domain-joined server and synced on-prem users to Entra ID.
3. Verified sync in the Azure portal and in **Synchronization Service Manager**.
4. Changed an existing AD user and created a new one, forced a sync, and confirmed both changes showed up in Entra ID.
5. Turned on **password writeback**, so cloud password resets go back to on-prem AD.
6. Turned on **pass-through authentication**, so cloud sign-ins are checked against on-prem DCs, and confirmed it in the portal.
7. Deployed an extra server and installed the **Entra Password Protection** proxy and DC agent, so on-prem password changes are checked against banned-password lists.

## Key commands

```powershell
Import-Module ADSync
Get-ADSyncScheduler
Start-ADSyncSyncCycle -PolicyType Delta     # sync changes only
Start-ADSyncSyncCycle -PolicyType Initial   # full sync

# Make a test change on-prem, then sync
Set-ADUser jdoe -Title "Help Desk Analyst"
```

## Notes

| Sign-in method | Where the password is checked |
| --- | --- |
| Password hash sync | In the cloud, against a hash of the hash |
| Pass-through authentication | On-prem, by an agent that contacts the DCs |
| Federation (AD FS) | On-prem, by AD FS servers |

- The UPN suffix on-prem has to match a verified domain in Entra, or users sync as `@<tenant>.onmicrosoft.com`.
- The default sync cycle runs every 30 minutes. A delta sync pushes a change right away.
