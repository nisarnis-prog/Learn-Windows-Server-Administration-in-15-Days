# Lab setup and prerequisites

### Isolated systems
Build a private virtual switch and install Windows Server 2025 on FS01 (192.168.50.40/24) with two disks: the system disk and an empty lab data disk. Place Windows 11 Pro or Enterprise CLIENT01 at 192.168.50.20/24. For domain exercises, use DC01 (192.168.50.10/24), AD DNS and ad.example.com. See the Active Directory guide for domain setup and join, DNS Days 04 and 10 for record diagnosis, and Networking Days 06-11 for addressing and protocol checks. A static network suffices; consult the DHCP guide for an optional isolated scope.

### Preparation
Use documented lab identities for client tests and authorized administration. Keep console access available while practicing firewall, address or role changes. Use a disposable NTFS data volume E: and a separate backup destination; do not detach the OS disk. Create E:\Shares\Finance only on the verified data volume. Standalone file tests use FS01 local identities and an approved lab name resolver or direct IP where suitable. Domain tests use domain accounts and DC01 for AD DNS. Keep the isolated network without a gateway. Stage approved Microsoft-signed updates externally. Day 04 explains VAMT proxy activation for eligible licenses without adding a gateway. Use evaluation media within its terms if authorized activation is unavailable. Use Kerberos only on the domain track. For standalone remoting require a trusted matching WinRM HTTPS listener, explicit authorized local credentials and restricted management access.

### Change boundaries
Get-* commands primarily read configuration; report export and backup write files. Role installation, formatting, share or ACL changes, updating or restoring alter state. Limit changes to the lab, record baselines, preserve separate backups and compare infrastructure and client behavior before and after.
