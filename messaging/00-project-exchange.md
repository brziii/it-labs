# Project: Exchange Server messaging environment with internet mail

## Brief

Build a company mail system from bare Hyper-V: a Windows router for NAT, a domain controller, an Exchange Server SE mailbox server and a Windows 11 client with Outlook. Organize mailboxes by department and send mail to the internet using a registered public domain.

## Design

| VM | OS | Address | Role |
| --- | --- | --- | --- |
| DC | Windows Server 2025 | 192.168.10.1 | AD DS, DNS, DHCP |
| MailSrv | Windows Server 2025 (8 GB fixed RAM, 4 vCPU, extra 1 TB data disk) | 192.168.10.5 | Exchange Server SE (Mailbox role) |
| RAS | Windows Server 2025, two NICs | 192.168.10.254 (LAN) + two public IPs | RRAS NAT router, caching-only DNS |
| PC | Windows 11 | DHCP reservation | Outlook client |

## Build, phase 1: infrastructure

1. **Hyper-V**: a private switch for the lab and an external switch for the router only. Generation 2 VMs with guest services on and automatic checkpoints off.
2. **Router**: Remote Access role with **RRAS NAT**, a caching-only DNS server with public forwarders, and a **second public IP** reserved for the mail server.
3. **Active Directory**: new forest, AD Recycle Bin turned on, and GPOs to control Windows Update and enforce UAC Admin Approval Mode.
4. **OUs, users and groups**: a company OU with department OUs (IT, Sales, Finance, Resources, Contacts, Shared Mailboxes), universal security groups for each department, and users with their Department attribute filled in.
5. **DNS**: forwarders, an AD-integrated reverse lookup zone, scavenging, and `mail` / `webmail` A records with PTRs.
6. **DHCP**: a full-subnet scope with exclusions for static devices, options 003/006/015, and a reservation for the PC.

## Build, phase 2: Exchange

1. MailSrv: joined the domain, brought the data disk online as `D:`, and installed the prerequisites (UCMA, Visual C++, IIS URL Rewrite).
2. Installed Exchange Server SE (Mailbox role), with AD preparation done by setup.
3. **Certificate**: a self-signed certificate covering `mail` and `webmail`, bound to SMTP and IIS (including the Exchange Back End site). Then **pushed it to every machine's Trusted Root store with a GPO**, so OWA and the EAC open with no certificate warnings.
4. **NAT for mail**: a NAT address pool with both public IPs, a **reservation** mapping the second public IP to MailSrv, and port forwarding for SMTP and HTTPS.
5. **Public DNS** for the registered domain: A, MX and SPF records pointing at the mail server's public IP.

## Build, phase 3: organization

| Area | Configuration |
| --- | --- |
| **Mailbox databases** | Separate databases per department plus an archive database, on the data disk, all mounted |
| **Mailboxes** | Each user placed in their department's database, with **in-place archives** in the archive database. Moved the Administrator mailbox with `New-MoveRequest` |
| **Groups** | Mail-enabled the security groups, required owner approval to join, and let one group receive mail from outside the organization |
| **Resource mailboxes** | Room and equipment mailboxes. Some are auto-booked and some have a **booking delegate** |
| **Shared mailbox** | A department shared mailbox with Full Access and Send As for specific users |
| **Address list** | A recipient-filtered list built from the Department attribute |
| **Transport** | Internet send connector, 50 MB connector limits, and 75 MB organization-wide limits |

```powershell
New-MoveRequest -Identity administrator -TargetDatabase ITDB
Get-MoveRequest | Get-MoveRequestStatistics
Enable-DistributionGroup -Identity Finance
Get-Mailbox | Format-Table Name, Database, ArchiveDatabase
```

## Testing
- Domain-joined the PC, signed in as a domain user, installed Office, and Outlook set itself up through Autodiscover.
- Sent mail between internal users in Outlook and OWA, and **out to an external mailbox**, where it arrived.
- Checked the public IP from the mail server: outbound traffic used its reserved public IP, separate from the rest of the network.

## Other labs in this series
- **Mail flow and compliance**: transport rules and compliance features.
- **Anti-spam, archiving and public folders**.
- **Backup and restore**: PST export of every mailbox, scheduled Windows Server Backup of the database volume, and a deleted-database recovery test (see [Exchange Server labs](01-exchange-server.md#backup-and-restore-lab-9)). Then a **second Exchange server**.
- **Database Availability Group (DAG)**: two-member DAG with a witness, database copies on both servers, and switchover/failover testing.

## Problems and fixes
- Exchange setup stopped at the readiness checks until **IIS URL Rewrite** was installed.
- RRAS only saw the second public IP after a **service restart**.
- The router's NAT setup wizard sometimes listed no adapters. Cancelling and running it again fixed it.

Related lab: [Exchange Server](01-exchange-server.md).
