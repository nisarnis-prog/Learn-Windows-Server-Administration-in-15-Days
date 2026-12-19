# Day 01 | What Is Windows Server?

A server provides named services across a network. A role is the workload the host supplies; clients discover it using DNS and contact an application protocol such as SMB or HTTPS. A workload can run on hardware or in a VM. In a small deployment, separate the file server from the domain controller so configuration, patching and recovery can be scoped to the affected service.

### Practical lab
1. Draw CLIENT01, DC01 and FS01 on the isolated subnet.
2. In Server Manager inspect Local Server and inventory computer name, OS and role status.
3. On CLIENT01, identify DC01 as the DNS and identity dependency and FS01 as the future file-service endpoint.
4. Record how the lab administrator reaches the console if network management fails.

### Commands
```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, LastBootUpTime
```

### Verify and recover
Expect a Windows Server 2025 caption when running on FS01. Compare the output with Server Manager. This is read-only. Save a dated inventory before adding roles and update it after changes.
