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
| 9. Backup and a second server | PST exports of every mailbox to a file share, Windows Server Backup of the databases, a simulated database loss and restore, and building a second Exchange server |
| 10. Database Availability Group | Two-member DAG with a witness server, a second Exchange server with its own trusted certificate, database copies on both servers, and round-robin DNS for `mail` |

## Mailbox databases (Lab 5)

Each department got its own database on the data disk instead of everything living in the default database on `C:`.

| Step | Where | What I did |
| --- | --- | --- |
| Create | EAC → **servers → databases → +** | Name (for example `ITDB`), the Exchange server, the `.edb` path and the log folder, both under `D:\EXDB\<name>` |
| Mount | EAC → database → **… → Mount**, or restart the Information Store | A new database has no files until it is mounted |
| Place users | `Enable-Mailbox -Database` or `New-MoveRequest` | Each user lives in their department's database |
| Archive | Separate archive database | `Enable-Mailbox -Archive -ArchiveDatabase` puts the in-place archive there |
| Check | `Get-MailboxDatabase -Status` | Every database shows `Mounted: True` on the right path |

Keeping one database per department means one department's database can be dismounted, restored or moved without taking down everyone else's mail, which is exactly what the backup lab tests.

## Backup and restore (Lab 9)

### Export every mailbox to PST

A file share on a separate backup volume (`E:\PSTBackup`, shared as `pstbackup`) holds one PST per mailbox. The Exchange server needs write access to the share.

```powershell
Get-Mailbox | ForEach-Object {
  New-MailboxExportRequest -Mailbox $_.Alias -FilePath "\\MailSrv\pstbackup\$($_.Alias).pst"
}
Get-MailboxExportRequest                                # repeat until all are Completed
Get-MailboxExportRequest | Remove-MailboxExportRequest  # clean up finished requests
```

The `-FilePath` has to be a UNC path, even when the share is on the same server.

### Scheduled Windows Server Backup

| Step | What I did |
| --- | --- |
| Install | Server Manager → Add Roles and Features → Features → **Windows Server Backup** (restart if one is pending) |
| Items | **Local Backup → Backup Schedule → Custom**: the whole `D:` drive (all department databases), plus the default database folder under `C:\Program Files\Microsoft\Exchange Server\V15\Mailbox` without selecting all of `C:` |
| VSS | Advanced Settings → **VSS copy backup** |
| Schedule | Once a day at 9:00 PM |
| Destination | **Back up to a volume** → the dedicated backup volume (`E:`) |
| First run | **Backup Once → Scheduled backup options**, run twice so there are two restore points |

### Simulated database loss and recovery

1. EAC → databases → `SalesDB` → **Dismount**.
2. Deleted the `SalesDB` folder under `D:\EXDB` to stand in for corrupted database and log files.
3. Confirmed the damage: a Sales user's OWA showed "Something went wrong" and could not load the mailbox, while users in other databases were unaffected.
4. Windows Server Backup → **Recover** → this server → the older backup → **Files and folders** → only `D:\EXDB\SalesDB`.
5. Recovery options: **Original location**, **Overwrite the existing versions**, and **Restore access control list (ACL) permissions**.
6. EAC → `SalesDB` → **Mount**. The Sales user's OWA worked again with mail intact.

### Second Exchange server

Lab 9 ends by building a second server (`MailSrv2`) that will join the DAG in Lab 10. It is a domain-joined Windows Server VM with the same disk layout as the first server, because DAG database copies use the same paths on every member.

| Drive | First server | Second server |
| --- | --- | --- |
| `C:` | OS and Exchange binaries | OS and Exchange binaries |
| `D:` | Databases (`D:\EXDB`) | Databases: a new 1 TB dynamic VHDX, brought online, initialized as GPT, NTFS, no label |
| `G:` | DVD drive (moved off `D:`) | DVD drive (moved off `D:`) |

Before shutting it down, I checked that both servers showed up under **Computers** in ADUC.

## Database Availability Group (Lab 10)

The goal was a copy of every department database on both servers, with automatic failover between them. Only the domain controller and the two mail servers were running.

### Install Exchange on the second server

| Step | What I did |
| --- | --- |
| Prep | Confirmed `C:`, `D:` and `G:`, turned off IE Enhanced Security Configuration, and installed UCMA and Visual C++ from the ISO's prerequisites folder |
| Setup | Same as Lab 4: Mailbox role, let setup install the Windows roles it needs, diagnostic data off. No organization page this time, because the organization already exists |
| Readiness | Failed on the missing **IIS URL Rewrite** module. Installed it, then **Retry → Install** |
| After | Restarted, ejected the ISO, and added EAC, EMS, IIS Manager and Group Policy Management shortcuts |

### Certificate

The second server needs a certificate that clients already trust, or OWA on it throws certificate errors.

1. EAC → **servers → certificates** → select `MailSrv2` → **+ → self-signed certificate**, named `MailSrv2 Cert`.
2. Kept the default names and added `localhost` and `mail.example.com`, for six in total: the server FQDN, `autodiscover.example.com`, the host name, the domain, `localhost` and `mail.example.com`.
3. Assigned it to **SMTP** and **IIS**, then checked that it listed IMAP, POP, IIS and SMTP.
4. IIS Manager: bound **Default Web Site** (https, 443) and **Exchange Back End** (https, 444) to the new certificate, then restarted the IIS Admin service.
5. Exported the server's certificates without private keys from the Certificates snap-in and imported them into the same **Trusted Root Certification Authorities** GPO used in Lab 5.
6. Ran `gpupdate /force` on all three servers. `https://mailsrv2.example.com/ecp` then opened with no certificate warning.

### Witness permissions

A two-member DAG needs a third vote, which comes from a file share on a witness server. Here the witness was the domain controller, which works in a lab but should be a separate member server in production.

Exchange needs admin rights on the witness, so in ADUC → **Builtin → Administrators** I added the **Exchange Trusted Subsystem** group.

### Create the DAG

| Step | Where | What I did |
| --- | --- | --- |
| Create | EAC on the first server → **servers → database availability groups → +** | Name (`ExampleDAG`), witness server (the DC), witness directory `C:\DAGWitness`, and a static DAG IP (excluded from DHCP) |
| Member 1 | DAG → **Manage DAG membership** | Added `MailSrv` only. This installs Failover Clustering on it |
| Member 2 | DAG → **Manage DAG membership** | Added `MailSrv2`. Adding members one at a time avoids install timeouts |

### Database copies

1. EAC → **databases** → `ArchiveDB` → **… → Add database copy** → `MailSrv2`, with no replay lag.
2. Repeated for `ITDB`, `MarketingDB` and `SalesDB`. The default "Mailbox Database ####" databases were left alone.
3. Because the `D:` layout matches, Exchange created `D:\EXDB\<name>` on the second server and seeded each copy on its own.
4. Each database then listed both servers under **Servers with copies**, with the active copy on `MailSrv`. A copy can be activated on either server by hand, and fails over on its own if the active server goes down.

### DNS and cluster checks

- DNS: creating the DAG added an A record for its name. I added a second `mail` A record (and PTR) pointing to `MailSrv2`, so `mail.example.com` round-robins between the two servers.
- **Failover Cluster Manager**: the DAG's cluster showed both nodes **Up** and its cluster network **Up**.

```powershell
New-DatabaseAvailabilityGroup -Name ExampleDAG -WitnessServer DC -WitnessDirectory C:\DAGWitness -DatabaseAvailabilityGroupIpAddresses 10.0.0.30
Add-DatabaseAvailabilityGroupServer -Identity ExampleDAG -MailboxServer MailSrv
Add-DatabaseAvailabilityGroupServer -Identity ExampleDAG -MailboxServer MailSrv2
Add-MailboxDatabaseCopy -Identity SalesDB -MailboxServer MailSrv2 -ActivationPreference 2
Get-MailboxDatabaseCopyStatus * | Format-Table Name, Status, CopyQueueLength, ContentIndexState
Move-ActiveMailboxDatabase SalesDB -ActivateOnServer MailSrv2   # manual switchover
```

## Useful Exchange Management Shell commands

```powershell
Get-MailboxDatabase -Status | Format-Table Name, Server, Mounted, EdbFilePath
New-MailboxDatabase -Name SalesDB -Server MailSrv -EdbFilePath D:\EXDB\SalesDB\SalesDB.edb -LogFolderPath D:\EXDB\SalesDB
Enable-Mailbox -Identity jdoe -Database SalesDB
Enable-Mailbox -Identity jdoe -Archive -ArchiveDatabase ArchiveDB
New-MoveRequest -Identity jdoe -TargetDatabase ITDB
Enable-DistributionGroup -Identity Sales
Get-ExchangeCertificate | Format-List Thumbprint, Services, CertificateDomains
Get-SendConnector; Get-ReceiveConnector
Get-DatabaseAvailabilityGroup -Status
Get-MailboxDatabaseCopyStatus *
Get-MailboxExportRequest
Test-ServiceHealth; Get-Queue
```

## Notes

- Exchange depends on AD and DNS. When something broke, DNS was the first thing to check.
- New mailbox databases only create their files after the **Information Store** service restarts or the database is mounted.
- A self-signed certificate only stops browser warnings once every client trusts it. Pushing it with a GPO under **Trusted Root Certification Authorities** does that for the whole domain.
- Restoring a database with Windows Server Backup only works cleanly if the database is **dismounted** first and the ACLs are restored with the files.
- A PST export and a volume backup cover different failures: PSTs recover single mailboxes, the volume backup recovers whole databases.
- A DAG is not a backup. It protects against losing a server, but a deleted or corrupted item is copied to every member, so backups are still needed.
- DAG members need matching database paths. Building the second server with the same drive letters is what let the copies seed without extra setup.
