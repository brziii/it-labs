# Project: Highly available file server on a Windows Server domain

## Brief

Build a small Windows environment from scratch on Hyper-V: a domain with DHCP, users and groups, shared iSCSI storage, a two-node failover cluster, and a highly available file share that only one department can open. Then prove that it fails over without losing data.

## Design

All VMs are Generation 2, on one internal Hyper-V switch.

| Host | OS | Address | Role |
| --- | --- | --- | --- |
| DC01 | Windows Server 2022 Datacenter | 10.10.1.1 (static) | AD DS, DNS, DHCP, iSCSI target |
| SRV01 | Windows Server 2022 Datacenter | 10.10.1.11 (static) | Cluster node |
| SRV02 | Windows Server 2022 Datacenter | 10.10.1.12 (static) | Cluster node |
| Desktop01 | Windows 11 | DHCP (.100–.200) | Test client |
| CLUSTER01 | Cluster name object | 10.10.1.50 | Cluster management |
| FS01 | Client access point | 10.10.1.51 | HA file server role |

Build order: DC01 (IP, then AD, then DHCP) → join the other machines → users and groups → iSCSI → cluster → file server → testing. Each VM got a checkpoint right after joining the domain.

## Build

### 1. Domain, DHCP and identity
- Promoted DC01 into a new forest with integrated DNS.
- Installed DHCP, completed the post-install step that **authorizes it in AD**, and created a scope from .100 to .200. That keeps the static servers and the cluster IPs out of the pool. Set **scope options** 006 (DNS) and 015 (domain name).
- Left Desktop01 on DHCP and confirmed its lease with `ipconfig /all` and in the DHCP console.
- In ADUC: created a department OU, two users, and a **global security group** with only one of the users in it.

### 2. Shared storage (iSCSI)
- Installed **iSCSI Target Server** on DC01, created two 2 GB dynamically expanding virtual disks on one target, and allowed only the two node IPs.
- On each node: **iSCSI Initiator > Quick Connect** to the target, then **Volumes and Devices > Auto Configure**.
- Brought the disks online and formatted them from **SRV01 only**. On SRV02 I only rescanned, because formatting the same disk from both nodes corrupts it.

### 3. Failover cluster
- Installed Failover Clustering and the File Server role on both nodes.
- Ran **Validate Configuration** (all tests). Yellow warnings for a single network were expected. Red failures had to be fixed first.
- Created the cluster with a static IP and added all eligible storage. One disk became the **disk witness** for quorum and the other was available storage.

### 4. HA file server with least-privilege access
- **Configure Role > File Server for general use** with its own client access point and the available cluster disk.
- **Add File Share > SMB Share – Quick**.
- **NTFS permissions** (on the owner node): disabled inheritance, removed `Users` and `CREATOR OWNER`, kept `Administrators` and `SYSTEM`, and gave the department group **Modify**.
- **Share permissions**: removed `Everyone` and gave Administrators Full Control and the department group Change.

```powershell
Grant-SmbShareAccess -Name DeptShare -ScopeName FS01 -AccountName "CORP\DeptGroup" -AccessRight Change -Force
Revoke-SmbShareAccess -Name DeptShare -ScopeName FS01 -AccountName Everyone -Force
```

## Testing

| Test | Expected | Result |
| --- | --- | --- |
| Group member opens `\\FS01\DeptShare` and creates a file | Allowed | Pass |
| Non-member opens the same path | Access denied | Pass |
| **Move** the role to the other node in Failover Cluster Manager | Owner node and disk owner change, status goes back to Running | Pass |
| Open the share again after the move | File still there | Pass |
| Power off the owner node | Role fails over by itself | Pass |

## Problems and fixes
- **A user added to the group was still denied.** Group membership is read at sign-in, so the user had to sign out and back in to get a new access token.
- **Domain join failed.** The server's DNS has to point at the DC, not the router or the internet.
- **Permissions didn't stick.** NTFS changes have to be made on the node that currently owns the disk, because it is only online there.

## Extensions I practised
- Moved the iSCSI target to a dedicated **SAN VM** instead of the DC.
- Ran a **VM on the cluster**: nested virtualization and MAC spoofing on the nodes, a **Cluster Shared Volume**, and **live migration** between nodes.
- Two clustered VMs talking to each other: the virtual switch needs the **same name on every node**, otherwise the VMs lose their network after a failover.

Related labs: [AD DS, DNS and DHCP](01-ad-dns-dhcp.md), [Failover clustering](03-failover-cluster.md), [Storage Spaces Direct](04-storage-spaces-direct.md).
