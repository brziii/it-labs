# Hyperconverged infrastructure with Storage Spaces Direct

## Goal

Build a 3-node HCI cluster where each node's local disks are pooled into shared, fault-tolerant storage. No SAN or iSCSI needed.

## Lab layout

Three VMs (**HCI-NODE01 to 03**) with 2 vCPUs, 6 GB RAM, a 60 GB OS disk, and **two extra 20 GB data disks each**, on an internal network, all domain-joined and placed in a dedicated OU.

## What I built

1. Enabled **nested virtualization** on the host so the nodes could run Hyper-V themselves.
2. Gave each node a static IP and joined it to the domain.
3. Installed Hyper-V, Failover Clustering, Data Center Bridging and File Server on every node.
4. Ran cluster validation with the Storage Spaces Direct tests included.
5. Created the cluster without storage, then enabled **S2D**, which claimed all six data disks into one pool.
6. Created a **Cluster Shared Volume** and confirmed every node could see it.

## Key commands

```powershell
# On the host, with the VMs off
"HCI-NODE01","HCI-NODE02","HCI-NODE03" | ForEach-Object {
    Set-VMProcessor -VMName $_ -ExposeVirtualizationExtensions $true
}

# On each node
Install-WindowsFeature Hyper-V, Failover-Clustering, Data-Center-Bridging, FS-FileServer -IncludeManagementTools -Restart

# From one node
Test-Cluster -Node HCI-NODE01, HCI-NODE02, HCI-NODE03 -Include "Storage Spaces Direct", Inventory, Network, "System Configuration"
New-Cluster -Name HCI-CL01 -Node HCI-NODE01, HCI-NODE02, HCI-NODE03 -NoStorage -StaticAddress 10.10.1.60
Enable-ClusterStorageSpacesDirect
New-Volume -FriendlyName "Volume1" -FileSystem CSVFS_ReFS -StoragePoolFriendlyName S2D* -Size 20GB

Get-StoragePool; Get-PhysicalDisk; Get-ClusterSharedVolume
```

## Notes

- S2D only claims disks that are blank and not already partitioned.
- With three nodes, S2D defaults to a three-way mirror, so usable space is about one third of the raw capacity.
