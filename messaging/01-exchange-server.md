# Exchange Server labs

A series of labs building and running Exchange Server SE on Hyper-V, from an empty host to a highly available mail system. The skills-assessment build is written up as a project: [Exchange messaging environment](00-project-exchange.md).

| Lab | What I built |
| --- | --- |
| 1. Hyper-V | Private and external virtual switches, Generation 2 VMs with guest services on and automatic checkpoints off, and fixed memory for the Exchange VM |
| 2. Router and AD | A Windows Server **RRAS NAT router** with caching-only DNS, then a domain controller in a new forest |
| 3. OUs and client | Department OUs, users and groups, and a domain-joined Windows 11 PC |
| 4. Exchange install | Data disk, prerequisites (UCMA, Visual C++, IIS URL Rewrite), and Exchange Server SE with the Mailbox role |
| 5. Mailboxes | Per-department mailbox databases, mailboxes, a self-signed certificate for `mail`/`webmail` bound to SMTP and IIS, and a GPO to trust it. Tested in OWA from several browsers and in Outlook |
| 6. Recipients and internet | Shared, room and equipment mailboxes, mail-enabled groups, contacts, plus a NAT reservation, port forwarding, and public DNS (A/MX/SPF) for internet mail |
| 7. Mail flow and compliance | Send and receive connectors, message size limits, transport rules, and compliance features |
| 8. Anti-spam, archiving, public folders | Anti-spam agents, in-place archives in a dedicated database, address lists, and public folders |
| 9. Backup and a second server | Exchange backup and recovery, and building a second Exchange server |
| 10. Database Availability Group | Two-member DAG with a witness server, database copies on both servers, and switchover/failover testing |

## Useful Exchange Management Shell commands

```powershell
Get-MailboxDatabase -Status | Format-Table Name, Server, Mounted, EdbFilePath
New-MailboxDatabase -Name SalesDB -Server MailSrv -EdbFilePath D:\DBs\SalesDB\SalesDB.edb -LogFolderPath D:\DBs\SalesDB
Enable-Mailbox -Identity jdoe -Database SalesDB
Enable-Mailbox -Identity jdoe -Archive -ArchiveDatabase ArchiveDB
New-MoveRequest -Identity jdoe -TargetDatabase ITDB
Enable-DistributionGroup -Identity Sales
Get-ExchangeCertificate | Format-List Thumbprint, Services, CertificateDomains
Get-SendConnector; Get-ReceiveConnector
Get-DatabaseAvailabilityGroup -Status
Get-MailboxDatabaseCopyStatus *
Test-ServiceHealth; Get-Queue
```

## Notes

- Exchange depends on AD and DNS. When something broke, DNS was the first thing to check.
- New mailbox databases only create their files after the **Information Store** service restarts or the database is mounted.
- A self-signed certificate only stops browser warnings once every client trusts it. Pushing it with a GPO under **Trusted Root Certification Authorities** does that for the whole domain.
