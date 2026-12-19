# Day 05 | Server Roles and Features

Roles deliver workloads. Role services implement parts of roles, and features support other workloads or administrative needs. IIS can host web content and applications. Hyper-V provides virtual networking, storage and computing for VMs; evaluate nested virtualization and resource requirements before training in a VM.

### Practical lab
1. In Server Manager > Manage > Add Roles and Features, select role-based installation on FS01.
2. Inspect File and Storage Services and its role services.
3. On an isolated disposable VM, inspect IIS role service choices and Hyper-V prerequisites without enabling unrelated components on FS01.
4. Inventory installed components before and after planned FSRM or Backup installation.

### Commands
```powershell
Get-WindowsFeature | Where-Object Installed | Select-Object Name, DisplayName
```

### Verify and recover
Expect the installed feature list from the local Server 2025 session. Install-WindowsFeature changes system state. Confirm restart need and management tools before installing an approved role; review dependencies and data before removal.
