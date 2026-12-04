# Exchange Server messaging

## What I built

1. Built the lab on **Hyper-V**: a domain controller and an Exchange Server VM joined to the domain.
2. Installed the prerequisites (.NET, Visual C++ runtimes, UCMA, IIS URL Rewrite) and **prepared Active Directory** (schema, AD, domains).
3. Installed the **Mailbox** role and created the Exchange organization.
4. Created **mailboxes** for existing AD users, and distribution groups.
5. Configured accepted domains, an **email address policy**, and send/receive connectors.
6. Signed in to **Outlook on the web (OWA)** as test users and sent mail between them.
7. Used **Group Policy** to push client settings to domain users.

## Key commands

```powershell
# AD preparation (run from the Exchange setup media)
.\Setup.exe /PrepareSchema /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF
.\Setup.exe /PrepareAD /OrganizationName:"Corp" /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF

# Exchange Management Shell
Enable-Mailbox -Identity jdoe
New-DistributionGroup -Name "Help Desk" -Members jdoe, asmith
Get-Mailbox | Format-Table Name, Database, PrimarySmtpAddress
Test-ServiceHealth
Get-Queue
```

## Notes

- Exchange depends heavily on AD and DNS. Most install failures I ran into came from prerequisites, or from DNS not resolving the DC.
- The Exchange Admin Center (EAC) and the Exchange Management Shell do the same jobs. The shell is quicker for bulk changes.
