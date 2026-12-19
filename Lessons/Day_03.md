# Day 03 | Installing Windows Server 2025

Choose edition and installation mode before boot. Server Core has a smaller local interface and uses remote management for most GUI workflows. Desktop Experience includes the local GUI. Switching between the two requires a clean installation.

### Practical lab
1. Create an isolated VM with supported virtual hardware, RAM and a new disposable disk.
2. Boot verified Microsoft installation media. Select the licensed/evaluation edition and Desktop Experience for local GUI exercises.
3. Choose Custom setup and verify the target disk by capacity and identity before formatting.
4. Set a strong lab administrator password and complete first sign-in. Use SConfig for initial setup on Core.

### Commands
```powershell
Get-ComputerInfo -Property WindowsProductName, WindowsInstallationType, OsBuildNumber
```

### Verify and recover
Compare the reported installation type with your intended mode. Confirm volume identity and OS startup before changing roles. On an existing machine, verify independent backup recovery first. In the lab, correct a wrong edition/mode by reinstalling the disposable VM.
