# Day 12 | Windows Server Update Management

Patching includes impact review, pilot deployment, restart planning and application verification. WSUS is deprecated and remains supported for Server 2025 according to applicable lifecycle. Alternatives such as Configuration Manager and Azure Update Manager have their own eligibility, costs and deployment requirements.

### Practical lab
1. Record current build, workload checks, recoverable backup and planned restart.
2. Review approved update applicability, known issues and update-specific recovery instructions.
3. On a connected staging system, obtain the approved package and prerequisites from Microsoft Update Catalog or your approved distribution tool. Verify source, signature and applicability. Transfer through approved media or an isolated share, install in the pilot VM, then restart.
4. Repeat the workload tests and compare event logs and update inventory; record the go/no-go decision.

### Commands
```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 8
Get-CimInstance Win32_OperatingSystem | Select-Object BuildNumber, LastBootUpTime
```

### Verify and recover
Get-HotFix does not enumerate every servicing action. Compare update history, build and the actual behavior. Follow the specific supported rollback or recovery method if the pilot fails rather than assuming that any update can be uninstalled.
