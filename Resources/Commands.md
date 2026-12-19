# Command reference

### Day 01 | What Is Windows Server?
```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, LastBootUpTime
```

### Day 02 | Windows Server Editions and Licensing
```powershell
Get-CimInstance Win32_Processor | Select-Object DeviceID, NumberOfCores, NumberOfLogicalProcessors
```

### Day 03 | Installing Windows Server 2025
```powershell
Get-ComputerInfo -Property WindowsProductName, WindowsInstallationType, OsBuildNumber
```

### Day 04 | Initial Server Configuration
```powershell
Get-NetIPConfiguration
Resolve-DnsName 'dc01.ad.example.com'
Test-ComputerSecureChannel
```

### Day 05 | Server Roles and Features
```powershell
Get-WindowsFeature | Where-Object Installed | Select-Object Name, DisplayName
```

### Day 06 | Windows Server Storage Management
```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, OperationalStatus
Get-Volume | Select-Object DriveLetter, FileSystem, HealthStatus, SizeRemaining
```

### Day 07 | File Server and SMB Shares
```powershell
Get-SmbShare -Name Finance | Select-Object Name, Path, EncryptData
Test-NetConnection -ComputerName FS01 -Port 445
```

### Day 08 | NTFS vs Share Permissions
```powershell
Get-SmbShareAccess -Name Finance
Get-Acl -LiteralPath 'E:\Shares\Finance' | Format-List Owner, AccessToString
```

### Day 09 | File Server Resource Manager
```powershell
Get-WindowsFeature FS-Resource-Manager
Get-FsrmQuota
```

### Day 10 | Windows Server Backup
```powershell
wbadmin get versions
Get-FileHash -LiteralPath 'E:\Shares\Finance\LabReport.csv'
```

### Day 11 | Shadow Copies and Previous Versions
```powershell
vssadmin list shadows /for=E:
vssadmin list shadowstorage /for=E:
```

### Day 12 | Windows Server Update Management
```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 8
Get-CimInstance Win32_OperatingSystem | Select-Object BuildNumber, LastBootUpTime
```

### Day 13 | Remote Server Administration
```powershell
Test-WSMan -ComputerName FS01 -Authentication Kerberos
Invoke-Command -ComputerName FS01 -Authentication Kerberos -ScriptBlock { hostname }
```

### Day 14 | Event Viewer and Performance Monitoring
```powershell
Get-WinEvent -FilterHashtable @{LogName='System';Level=2;StartTime=(Get-Date).AddHours(-2)} -MaxEvents 20
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 2 -MaxSamples 3
```

### Day 15 | Windows Server Security and Troubleshooting
```powershell
Get-Service -Name LanmanServer | Select-Object Name, Status
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-SmbShareAccess -Name Finance
```
