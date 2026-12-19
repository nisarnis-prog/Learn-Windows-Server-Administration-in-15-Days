# Day 10 | Windows Server Backup

File recovery, system state and bare-metal recovery cover different failures. Keep separately protected versions and test recovery regularly. The 3-2-1 approach uses three copies, two media types and one off-site copy. RPO is acceptable data loss in time; RTO is the target recovery duration.

### Practical lab
1. Add Windows Server Backup from Server Manager Features.
2. Open Windows Server Backup > Backup Once and select the disposable data folder or authorized volume and a separate destination.
3. Record backup version and completion events.
4. Modify a sample file, then use Recover to restore its earlier copy to an alternate folder and compare expected data and permissions.

### Commands
```powershell
wbadmin get versions
Get-FileHash -LiteralPath 'E:\Shares\Finance\LabReport.csv'
```

### Verify and recover
Run the inventory from an authorized elevated local session. Compare hashes of known test files from the backed-up and restored versions. Schedule and monitor retention after testing. Test system-state or bare-metal recovery only in a separate recovery environment.
