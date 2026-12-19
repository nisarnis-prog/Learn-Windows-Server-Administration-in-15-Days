# Day 06 | Windows Server Storage Management

A physical disk may hold GPT partitions and formatted volumes. NTFS supports facilities used in this lab. ReFS offers integrity and scalability features with distinct workload and edition constraints. Storage Spaces pools disks and presents virtual disks with selected resiliency. RAID or resiliency does not replace independent backups.

### Practical lab
1. Attach a new empty lab data disk to FS01.
2. In Disk Management identify it by disk number and capacity. Initialize only that empty disk as GPT, make a simple volume E:, and use NTFS.
3. Compare the disk, partition and volume in the OS.
4. For pooling practice attach other disposable empty disks, inspect Get-PhysicalDisk and confirm CanPool before planning a supported layout.

### Commands
```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, OperationalStatus
Get-Volume | Select-Object DriveLetter, FileSystem, HealthStatus, SizeRemaining
```

### Verify and recover
Expect E: to appear as healthy NTFS. Record the storage identity before writing data. Before removing the lab disk, copy needed files away, take services offline deliberately and detach only the correct disk.
