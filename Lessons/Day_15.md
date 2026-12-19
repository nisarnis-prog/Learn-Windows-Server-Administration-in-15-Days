# Day 15 | Windows Server Security and Troubleshooting

Use least privilege, patching, endpoint protection, firewall restrictions, monitoring and recovery testing. Troubleshoot by reproducing a narrow symptom and checking dependencies one at a time. Keep a control account and a rollback point while changing access.

### Practical lab
1. On FS01 capture current service, firewall and ACL state.
2. Reproduce a denied Finance read from CLIENT01 as a permitted standard user and check DNS, SMB reachability, SMB permissions and NTFS ACL.
3. Adjust only the confirmed lab problem after recording the old setting.
4. Repeat tests as pilot and control user and verify monitoring/backup still works.

### Commands
```powershell
Get-Service -Name LanmanServer | Select-Object Name, Status
Get-NetFirewallProfile | Select-Object Name, Enabled
Get-SmbShareAccess -Name Finance
```

### Verify and recover
Expect the SMB service to be running on FS01 with the intended firewall and permissions. Roll back the single ACL or rule change if the result differs. Keep test data and logs private and use approved safe configuration baselines for production.
