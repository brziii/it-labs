# Hyper-V high availability: failover clustering

## Lab layout

- **DC01**: domain controller, also the **iSCSI target** (shared storage).
- **SRV1, SRV2**: Windows Server 2022 cluster nodes, each with two NICs (client network and storage/heartbeat).

## What I built

1. Installed **iSCSI Target Server** on DC01 and created virtual disks for the cluster (a small witness disk and data disks), presented to the nodes by IP.
2. Connected both nodes with the **iSCSI Initiator**, then brought the disks online and formatted them from one node.
3. Installed Failover Clustering on both nodes, ran **cluster validation**, and created the cluster with a static cluster IP.
4. Set the quorum to use the disk witness.
5. Deployed a **highly available file server** role and a share on it.
6. Tested **failover and failback**: shut down the owning node while copying a file and watched the role move to the other node.
7. Configured **Cluster-Aware Updating** so nodes are drained, patched and rebooted one at a time.

## Cluster-Aware Updating (self-updating mode)

1. Gave the nodes a second NIC on an external switch, enabled only when they needed internet.
2. In the CAU console: connected to the cluster, previewed the available updates, and reviewed the Updating Run Profile.
3. Moved the nodes, the cluster and the file server objects into their own OU. Gave the **cluster name object (CNO)** the *Create Computer objects* permission on that OU, so it can create the CAU role's computer account.
4. Added the **CAU clustered role** with self-updating on a monthly maintenance window.
5. Ran **Apply updates to this cluster** and watched the order: drain a node → update → restart → resume → next node.

## Key commands

```powershell
# On the nodes
Install-WindowsFeature Failover-Clustering -IncludeManagementTools
Test-Cluster -Node SRV1, SRV2
New-Cluster -Name CLUSTER1 -Node SRV1, SRV2 -StaticAddress 10.10.1.50
Set-ClusterQuorum -DiskWitness "Cluster Disk 1"
Add-ClusterFileServerRole -Name FS-HA -Storage "Cluster Disk 2" -StaticAddress 10.10.1.51
Move-ClusterGroup -Name FS-HA -Node SRV2
Get-ClusterGroup; Get-ClusterNode
```

## Notes

- Format the shared disks from **one node only**. The other node just rescans.
- In remote-updating mode, the machine running the CAU console coordinates the run. In self-updating mode, the node that owns the CAU role does.

- Run validation before every build and after any change. Microsoft support expects a passing report.
- Quorum decides whether the cluster keeps running when nodes fail. With two nodes, a witness is essential.
