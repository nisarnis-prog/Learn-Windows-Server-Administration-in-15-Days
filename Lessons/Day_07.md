# Day 07 | File Server and SMB Shares

SMB publishes a share tied to a local directory. A UNC path names the server and share, independently of the drive letter used on the server. Keep SMB1 disabled. Apply signing and encryption as supported by your clients and policy. Restrict SMB to intended networks.

### Practical lab
1. On FS01 create E:\Shares\Finance on the lab data volume.
2. Open Server Manager > File and Storage Services > Shares and use New Share > SMB Share - Quick.
3. Choose the folder and name it Finance. Assign intended access groups and verify both ACL layers.
4. On CLIENT01 open `\\FS01\Finance` as the pilot user. Use a control account to confirm lack of access.

### Commands
```powershell
Get-SmbShare -Name Finance | Select-Object Name, Path, EncryptData
Test-NetConnection -ComputerName FS01 -Port 445
```

### Verify and recover
Run the first command on FS01 and the second from CLIENT01. A reachable port does not prove permission. During teardown remove only the intended share after checking active use; retain or dispose of lab data separately.
