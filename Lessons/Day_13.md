# Day 13 | Remote Server Administration

Choose the tool by task. RSAT and Server Manager manage supported roles. Windows Admin Center provides browser management through an authorized gateway. PowerShell Remoting runs commands on approved endpoints. RDP exposes a desktop and should be limited to tasks and users that need it.

### Practical lab
1. From an authorized management station resolve FS01 and add it to Server Manager.
2. Confirm WSMan listener and approved firewall scoping locally or through your existing administration path.
3. For the domain track use the hostname, AD DNS, in-sync clocks and explicit Kerberos. On a standalone server, use an approved WinRM HTTPS listener, a trusted certificate matching the hostname, an authorized local account and explicit credentials. Skip that exercise if those prerequisites are unavailable. The Kerberos commands below are for the domain track.
4. For a necessary RDP exercise, require private access, Network Level Authentication and authorized group membership. Preserve console access.

### Commands
```powershell
Test-WSMan -ComputerName FS01 -Authentication Kerberos
Invoke-Command -ComputerName FS01 -Authentication Kerberos -ScriptBlock { hostname }
```

### Verify and recover
The first checks WSMan response; the second should return FS01 if endpoint permissions permit. Keep management ports off the public network. Remove temporary lab permissions or scoped firewall rules once verified.
