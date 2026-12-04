# Hyperconverged infrastructure with Storage Spaces Direct

## Goal

Build a 3-node hyperconverged cluster: each node's local disks are pooled into shared, fault-tolerant storage with **Storage Spaces Direct (S2D)**, and the same nodes run the VMs. No SAN or iSCSI. Then live-migrate a VM between nodes.

## 1. Build the nodes

1. Created three VMs, **HCI-NODE01–03**: 2 vCPUs, 6 GB RAM, 60 GB OS disk, internal switch.
2. Gave each node two data disks: **Settings → Add Hardware → SCSI Controller → Add → Hard Drive → New**, dynamically expanding, 20 GB, named by node (`N01-00.vhdx`, `N01-01.vhdx`, …). That's six blank disks in total.
3. With the VMs **off**, turned on **nested virtualization** from the host so the nodes can run Hyper-V themselves:
   ```powershell
   "HCI-NODE01","HCI-NODE02","HCI-NODE03" | ForEach-Object {
       Set-VMProcessor -VMName $_ -ExposeVirtualizationExtensions $true
   }
   ```
4. Installed Windows Server 2022 Datacenter on each, renamed it, set static IPs (`10.0.0.21`–`.23/24`) and joined the domain.
5. On the DC: created a **Cluster01** OU and moved the three computer objects into it, so cluster objects and policies stay together.

## 2. Roles and features

Signed in to each node as a domain admin:

```powershell
Install-WindowsFeature -Name Hyper-V, Failover-Clustering, Data-Center-Bridging, `
    RSAT-Clustering-PowerShell, Hyper-V-PowerShell, FS-FileServer -IncludeManagementTools -Restart
```

## 3. Validate and create the cluster

1. From HCI-NODE01, ran validation with the S2D tests:
   ```powershell
   Test-Cluster -Node HCI-NODE01,HCI-NODE02,HCI-NODE03 `
       -Include "Storage Spaces Direct","Inventory","Network","System Configuration"
   ```
   Read the report for failures before going on. Warnings about having only one network were expected in a lab.
2. Installed the **Failover Cluster Management Tools** (Server Manager → Features → RSAT → Feature Administration Tools → Failover Clustering Tools).
3. **Failover Cluster Manager → Create Cluster**: added the three nodes, named the cluster `hci-cluster01`, and finished the wizard. At this point it had no storage yet.

## 4. Turn on S2D and create a volume

```powershell
# Claim every eligible disk on every node into one pool
Enable-ClusterStorageSpacesDirect -CimSession hci-cluster01 -CacheState Disabled

# Carve a resilient volume out of the pool and mount it as a CSV
New-Volume -FriendlyName "Volume1" -StoragePoolFriendlyName "S2D*" `
    -FileSystem CSVFS_ReFS -Size 20GB
```

- `-CacheState Disabled`: all six virtual disks report as the same media type, so there's no faster tier to use as cache.
- The new volume showed up on **every** node as `C:\ClusterStorage\Volume1`.

Checked the pool:

```powershell
Get-StoragePool -FriendlyName "S2D*" |
    Select-Object FriendlyName, OperationalStatus, HealthStatus, Size, AllocatedSize
Get-StoragePool -FriendlyName "S2D*" | Get-PhysicalDisk
Get-ClusterSharedVolume
```

All six data disks were in the pool, and it showed **OK / Healthy**.

## 5. A clustered VM and live migration

1. **Failover Cluster Manager → Roles → Virtual Machines → New Virtual Machine**, picked a node, and stored the VM and its disk under `C:\ClusterStorage\Volume1`. Storage outside the CSV can't move between nodes.
2. The VM appeared under **Roles** with an **Owner Node**.
3. Right-clicked the VM → **Move → Live Migration → Best Possible Node**. It moved to another node while running, and the owner node changed. This is the same move the cluster makes for you when a node is drained for maintenance.

## Notes

- S2D only claims disks that are **blank** (no partitions) and not the boot disk. A disk with leftover partitions has to be wiped first.
- With three nodes, S2D defaults to a **three-way mirror**: every block is on three nodes, so usable space is about a third of raw capacity, and the volume survives losing a node.
- Nested virtualization has to be set while the VM is off. The nodes fail to install Hyper-V otherwise.
- *Hyperconverged* means compute and storage are on the same nodes. In a *converged* design, a separate storage cluster serves the Hyper-V hosts over SMB.
