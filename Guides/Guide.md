# Learn Windows Server Administration in 15 Days

Prepared by Nisar Muhammad · @nisarmohammed

## Lab setup and prerequisites

### Isolated systems
Build a private virtual switch and install Windows Server 2025 on FS01 (192.168.50.40/24) with two disks: the system disk and an empty lab data disk. Place Windows 11 Pro or Enterprise CLIENT01 at 192.168.50.20/24. For domain exercises, use DC01 (192.168.50.10/24), AD DNS and ad.example.com. See the Active Directory guide for domain setup and join, DNS Days 04 and 10 for record diagnosis, and Networking Days 06-11 for addressing and protocol checks. A static network suffices; consult the DHCP guide for an optional isolated scope.

### Preparation
Use documented lab identities for client tests and authorized administration. Keep console access available while practicing firewall, address or role changes. Use a disposable NTFS data volume E: and a separate backup destination; do not detach the OS disk. Create E:\Shares\Finance only on the verified data volume. Standalone file tests use FS01 local identities and an approved lab name resolver or direct IP where suitable. Domain tests use domain accounts and DC01 for AD DNS. Keep the isolated network without a gateway. Stage approved Microsoft-signed updates externally. Day 04 explains VAMT proxy activation for eligible licenses without adding a gateway. Use evaluation media within its terms if authorized activation is unavailable. Use Kerberos only on the domain track. For standalone remoting require a trusted matching WinRM HTTPS listener, explicit authorized local credentials and restricted management access.

### Change boundaries
Get-* commands primarily read configuration; report export and backup write files. Role installation, formatting, share or ACL changes, updating or restoring alter state. Limit changes to the lab, record baselines, preserve separate backups and compare infrastructure and client behavior before and after.


## Day 01 | What Is Windows Server?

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


## Day 02 | Windows Server Editions and Licensing

With the physical-core model, cover all physical cores with a minimum of eight per processor and sixteen per host. Standard permits two OSEs per complete physical-core license set. Datacenter permits unlimited OSEs on the fully licensed host. Standard can also run a physical instance used solely to host and manage its two virtual OSEs. Client access generally needs a valid CAL or equivalent unless a specific exception applies.

### Practical lab
1. Inventory a fictional host with one 12-core CPU.
2. Apply the sixteen-core host minimum and list the proposed three Windows Server VMs.
3. Compare two complete Standard sets with Datacenter, including any edition-specific requirements such as Storage Spaces Direct.
4. Document CAL exceptions or eligible subscription/SA rights against current Microsoft terms before procurement.

### Commands
```powershell
Get-CimInstance Win32_Processor | Select-Object DeviceID, NumberOfCores, NumberOfLogicalProcessors
```

### Verify and recover
Run on the physical host for a physical-core inventory. A VM reports its presented topology. Review current terms for VM-based licensing and workload mobility. This is a planning drill and makes no changes.


## Day 03 | Installing Windows Server 2025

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


## Day 04 | Initial Server Configuration

Set identity, addressing, DNS and time before roles. Member systems use internal DNS that can answer AD records and normally follow the domain time hierarchy. Record a console recovery route before changing a remote NIC.

### Practical lab
1. In Server Manager > Local Server rename the lab member FS01.
2. Configure FS01 as 192.168.50.40/24 with no default gateway. On the domain track use DC01 (192.168.50.10) for DNS. On the standalone track use an approved isolated resolver if available, or use IP addresses for tests that do not need DNS.
3. Check time source. Transfer approved signed updates into the lab from a connected staging system. For an eligible key, use Microsoft VAMT proxy activation: export activation data from an isolated VAMT host, acquire confirmation IDs on a connected VAMT host, and transfer them back using approved media. If no authorized activation method is available, use evaluation media within its terms.
4. Join ad.example.com with an authorized account if following the domain track. Restart and verify the member secure channel.

### Commands
```powershell
Get-NetIPConfiguration
Resolve-DnsName 'dc01.ad.example.com'
Test-ComputerSecureChannel
```

### Verify and recover
Confirm planned DNS and address. The last command applies to a domain member after join. If a remote IP change interrupts access, use console access to restore the recorded configuration rather than opening additional firewall paths.


## Day 05 | Server Roles and Features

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


## Day 06 | Windows Server Storage Management

A physical disk may hold GPT partitions and formatted volumes. NTFS supports facilities used in this lab. ReFS offers integrity and scalability features with distinct workload and edition constraints. Storage Spaces pools disks and presents virtual disks with selected resiliency. RAID or resiliency does not replace independent backups.

### Practical lab
1. Attach a new empty lab data disk to FS01.
2. In Disk Management identify it by disk number and capacity. Initialize only that empty disk as GPT, make a simple volume E:, and use NTFS.
3. Compare the disk, partition and volume in the OS.
4. For pooling practice attach other disposable empty disks, inspect Get-PhysicalDisk and confirm CanPool before planning a supported layout.

### Commands
```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, OperationalStatus
Get-Volume | Select-Object DriveLetter, FileSystem, HealthStatus, SizeRemaining
```

### Verify and recover
Expect E: to appear as healthy NTFS. Record the storage identity before writing data. Before removing the lab disk, copy needed files away, take services offline deliberately and detach only the correct disk.


## Day 07 | File Server and SMB Shares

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


## Day 08 | NTFS vs Share Permissions

Network access must pass both SMB and NTFS ACL evaluation. Local access uses NTFS rights. A user's group memberships, inherited entries and explicit denies all matter. Group-based access gives a reasonably consistent way to audit and change membership without editing every folder.

### Practical lab
1. Use Properties > Security > Advanced on E:\Shares\Finance to review inheritance before changing it.
2. Assign Readers share Read and NTFS Read, and Editors share Change and NTFS Modify.
3. Inspect Effective Access for NTFS with the intended accounts and compare share rights separately.
4. Test reading and creating a disposable file over UNC from CLIENT01 using pilot and control identities.

### Commands
```powershell
Get-SmbShareAccess -Name Finance
Get-Acl -LiteralPath 'E:\Shares\Finance' | Format-List Owner, AccessToString
```

### Verify and recover
Expect the reader to read, editor to perform intended edits, and the control account to be denied. Save the existing ACL and share permissions before changing them. Restore recorded settings through the proper management tools if any access test fails.


## Day 09 | File Server Resource Manager

FSRM applies file classifications and storage controls such as quotas and file screens. A hard quota blocks further writes at the limit. A soft quota tracks usage without blocking it. Quota templates define reusable limits and thresholds. File screening uses filename patterns, not inspection of the file's actual content.

### Practical lab
1. Install File Server Resource Manager on FS01 through the File and iSCSI Services role services.
2. In Tools > File Server Resource Manager create a quota template with a 50 MB soft limit and a threshold event.
3. Apply it to an isolated folder. Use disposable files to cross the threshold, then compare with a hard quota.
4. Generate a storage report and pilot a harmless temporary file screen in the test path.

### Commands
```powershell
Get-WindowsFeature FS-Resource-Manager
Get-FsrmQuota
```

### Verify and recover
The quota cmdlet requires the role service. For the lab, Install-WindowsFeature FS-Resource-Manager -IncludeManagementTools installs the role service and tools. Verify rollbacks by removing only the test quota and screen and retesting a previously blocked write.


## Day 10 | Windows Server Backup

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


## Day 11 | Shadow Copies and Previous Versions

VSS coordinates volume snapshots with system writers. Shared-folder shadow copies can expose prior files through Previous Versions when configured. Differential storage can fill and evict older copies. Losing the system or its storage can also lose local snapshots.

### Practical lab
1. On FS01 locate the Shadow Copies management view for the test data volume.
2. Configure an appropriate reserved area and schedule for E: in the lab, then create a snapshot before changing a disposable file.
3. On CLIENT01 open file or folder Properties > Previous Versions. Choose an earlier version and copy it to a different destination.
4. Compare the contents before restoring anything to its original path.

### Commands
```powershell
vssadmin list shadows /for=E:
vssadmin list shadowstorage /for=E:
```

### Verify and recover
Confirm the intended snapshots and used storage. To revert test settings, disable the temporary schedule after verifying no backup or recovery process needs it. Keep independent backups regardless of snapshot success.


## Day 12 | Windows Server Update Management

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


## Day 13 | Remote Server Administration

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


## Day 14 | Event Viewer and Performance Monitoring

Events are time-stamped records. Counters measure performance over time. Relate CPU, memory, disk and network data to the actual workload and user symptoms. Event severity is context, not proof of root cause.

### Practical lab
1. Record exact time, scope and symptoms.
2. In Event Viewer filter System and Application by time, level and source. Save relevant event IDs and messages.
3. In Performance Monitor record short samples of CPU use, available memory, disk read/write latency and network throughput.
4. Use Resource Monitor or Task Manager to connect counters to processes, then compare to a baseline.

### Commands
```powershell
Get-WinEvent -FilterHashtable @{LogName='System';Level=2;StartTime=(Get-Date).AddHours(-2)} -MaxEvents 20
Get-Counter '\Processor(_Total)\% Processor Time' -SampleInterval 2 -MaxSamples 3
```

### Verify and recover
No matching events can be a valid outcome. Counter names may be localized; list local counter sets when needed. Stop temporary collectors after testing and keep any machine or user identifiers private.


## Day 15 | Windows Server Security and Troubleshooting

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


## Troubleshooting scenarios

### 01 | Client can sign in but files are unavailable
Check FS01 SMB service, DNS and connectivity independently. Domain authentication alone does not prove file access.

### 02 | Inventory reports an unexpected OS
Check the host name and remote session target before making changes. Compare image and build with the inventory record.

### 03 | Proposal assumes one Standard set covers three VMs
Count virtual OSEs on that host. Consider another full Standard set or Datacenter and verify the actual agreement.

### 04 | Guest CPU count is used for host licensing
Replace guest inventory with the host's physical sockets and cores. VM licensing is a separate model.

### 05 | Installer can't find a disk
Verify storage attachment, virtual controller configuration and required driver support. Check size before allowing setup to write.

### 06 | VM boots into setup again
Disconnect the installer media or change boot order after installation. Verify the OS disk boots normally.

### 07 | Static address collides with another VM
Use the console and compare DHCP/static allocations. Restore a reserved unique IP and confirm client DNS resolution.

### 08 | Domain join fails after resolving the DC
Check the exact error, time and join rights. Confirm any existing computer account aligns with the intended reuse policy.

### 09 | Role install requests missing source files
Use a supported component source matching the installed version. Check the servicing log and installation result.

### 10 | Role installed but expected console is missing
Verify that management tools were included or install RSAT on your management station. The workload and tooling are distinct.

### 11 | A disk appears offline after attachment
Identify the intended disk and review signature collision or policy. Do not initialize or online an unknown existing disk.

### 12 | A volume fills while the pool still has capacity
Check physical pool, virtual disk and volume sizes independently. Growth at one layer may not extend the others.

### 13 | Port 445 works but access is denied
Check the effective user, share ACL and NTFS permissions. Resolve any conflicting cached SMB session credentials.

### 14 | Port 445 times out
Check name/address, active firewall profile, routes and SMB service status before touching permissions.

### 15 | Editor cannot save across SMB
Check the share Change grant, NTFS Modify grant and authenticated user. Test using the same connection that exhibited the failure.

### 16 | A child folder exposes sensitive contents
Inspect child inheritance and explicit entries against the resource owner’s access matrix, then verify narrowed access with a control identity.

### 17 | Soft limit alerts but writes succeed
That is normal. Review the goal and test hard enforcement separately if needed.

### 18 | An approved file type is blocked
Check the assigned screen and file group pattern. Apply a narrow documented exception rather than removing unrelated screens.

### 19 | Destination fills before the next run
Check usage and retention. Expand capacity or adjust supported retention while protecting the last verified recovery point.

### 20 | Restored document is an older revision than expected
Verify the backup timestamp and what was selected. Restore another valid version to a separate location if available.

### 21 | Older snapshots disappeared
Look for increased churn and storage limits. Recover the needed version from independent backup when local history is insufficient.

### 22 | Restoring a folder might replace recent files
Open or copy historical files elsewhere and compare both versions, then selectively recover approved files.

### 23 | Host says update does not apply
Check version, edition, architecture and supersedence. Use compatible packages rather than forcing installation.

### 24 | Update reports success but service fails
Compare post-restart logs and baseline. Confirm dependencies and investigate before deciding whether to roll back.

### 25 | Ping succeeds but remote management fails
Check DNS, listener, firewall profile/port and authentication. Then inspect endpoint authorization rather than widening exposure.

### 26 | Authorized RDP user cannot sign in
Review RDP role membership, user rights and explicit logon restrictions. Keep restrictions intact for unrelated accounts.

### 27 | Counter path is unavailable
Check installed counter sets and display language. Select the locally exposed name without changing the service.

### 28 | Shares are slow but CPU stays low
Check disk latency, NIC throughput, name resolution and authentication. Avoid unrelated CPU tuning.

### 29 | SMB service runs but clients time out
Confirm listener, address, DNS and scoped firewall/routing before changing user permissions.

### 30 | A proposed fix grants access to the control user
Reject or roll back the broad grant. Scope the permitted group and repeat both identities' tests.


## Interview questions and answers

### 01 | What makes a system a server?
It provides a service to other systems through a documented interface, for example SMB over TCP 445. The operating environment can be physical or virtual.

### 02 | Who supplies identity for a member file server?
AD DS on DC01 authenticates domain identities, while FS01 makes its own access decisions using permissions on shares and files.

### 03 | Why inventory dependencies first?
Knowing which host supplies DNS, identity or storage helps separate a shared infrastructure problem from a failure in one role.

### 04 | What is a CAL for?
It licenses eligible client access under the applicable terms. It does not grant an extra server instance.

### 05 | Do logical processors count as physical cores?
No. Use physical inventory and apply minimums when licensing by physical cores.

### 06 | Why might an admin choose Datacenter?
It has unlimited OSE rights when physically licensed and includes features such as Storage Spaces Direct, subject to implementation prerequisites.

### 07 | Why use verified source media?
It reduces supply-chain and integrity risk and gives a reproducible install version.

### 08 | Can you add Desktop Experience later to Server Core?
A clean install is required. Plan remote tools in advance if choosing Core.

### 09 | Why record firmware and disk setup?
It supports reproducible recovery and reduces the risk of choosing the wrong disk during reinstall.

### 10 | Why avoid a public fallback resolver on a member?
It cannot generally answer private AD records and can make DC discovery intermittent. Use approved internal resolvers.

### 11 | Why verify time before join?
Time divergence can disrupt authentication and makes log correlation difficult. Verify source and synchronization.

### 12 | What evidence indicates a successful join?
The expected domain membership and a healthy secure-channel test support the conclusion. Verify authorization with a standard domain sign-in.

### 13 | How does a role service differ from a role?
It provides part of the role's functionality, such as an optional IIS module or File Server Resource Manager within file services.

### 14 | Why avoid adding web server features to a file server by default?
An unnecessary role increases exposure and maintenance work. Separate or scope workloads to their actual operating requirements.

### 15 | What should a Hyper-V design verify?
Compatible CPU and firmware, sufficient memory and storage, intended switch mode, guest licensing and backup compatibility.

### 16 | Why use GPT?
It supports modern disk layout and larger devices. For a boot disk confirm UEFI and supported setup requirements.

### 17 | Why not substitute ReFS automatically?
Support differs by workload and feature. Check Microsoft documentation for the role, host edition and intended filesystem.

### 18 | Why isn't a mirror a backup?
The mirrored copies reflect recent writes, including destructive ones. An independent historical copy protects against a different class of failure.

### 19 | What does the UNC path identify?
FS01 and the published Finance share, which maps to a server-side folder. The client does not need the server's drive letter.

### 20 | What do SMB signing and encryption protect?
Signing provides integrity and message authenticity. Encryption also protects data confidentiality when enabled and negotiated.

### 21 | Why keep SMB1 disabled?
It is obsolete. If a device requires SMB1, plan supported client migration or replacement rather than opening the old protocol on this server.

### 22 | What rights does Modify add?
It generally permits writing and deleting content. Full Control includes permission management beyond ordinary editing.

### 23 | Why can local access work while SMB fails?
The network connection has the additional share-level check and may use a different sign-in identity.

### 24 | Why check inherited ACLs on the actual subfolder?
Child folders can have explicit entries or disabled inheritance. The parent's displayed list does not guarantee the child's effective access.

### 25 | Why pilot with a soft quota?
It exposes use patterns and threshold behavior before you risk interrupting real writes.

### 26 | How do auto-apply quotas differ?
They apply a template to subfolders under a designated path, useful when different folders require separately tracked quotas.

### 27 | What does a file screen evaluate?
File group name patterns. It cannot determine equal-content files renamed to another extension.

### 28 | What is system state recovery for?
It recovers selected OS and role configuration components. A bare-metal restore targets the critical volumes needed to rebuild the system.

### 29 | Why restore to an alternate folder first?
It preserves the live copy while you verify the correct historical version and ACLs.

### 30 | How can a backup be successful but unusable?
The jobs may exclude required data, recovery media may be inaccessible or integrity may fail. Actual restore tests establish usability.

### 31 | Why do backup tools use VSS?
It gives a point-in-time view and can coordinate supported application writers during backup.

### 32 | Why can Previous Versions be empty after configuring a schedule?
There may be no successful snapshot for that volume yet, or the share may point to another volume.

### 33 | Do shadow copies replace off-server backups?
No. Local snapshots share risks with source storage and may be removed or age out. Separate recovery copies cover broader failures.

### 34 | What does WSUS deprecation mean here?
Its Server 2025 role can still be used under support lifecycle, but it is no longer actively developed. Evaluate migration needs.

### 35 | Why capture same checks before and after restart?
Comparable results distinguish a new workload failure from a pre-existing condition.

### 36 | Why avoid assuming a universal uninstall path?
Some updates are permanent, superseded or have special recovery requirements. Verify the guidance and backup first.

### 37 | Why use hostname rather than raw IP in a Kerberos example?
Normal domain Kerberos uses a service identity associated with names. A lab configured for hostnames avoids inappropriate workarounds.

### 38 | What does an interactive session add?
It supports sequential commands in one remote context. Invoke-Command is useful for repeatable jobs and multiple authorized targets.

### 39 | Why separate network and endpoint checks?
A reachable WinRM listener may still deny access to a session configuration. Both must be authorized and functioning.

### 40 | Why record time before collecting logs?
It narrows relevant events and makes it possible to correlate different sources.

### 41 | Why use more than one counter?
A single high value can be normal. Latency, throughput and workload behavior together are stronger evidence.

### 42 | When use Resource Monitor?
Use it to identify processes associated with current activity. Performance Monitor can track changes over a longer interval.

### 43 | Why avoid broad admin grants to fix access?
They hide the root cause and increase impact. Determine the exact role and ACL required.

### 44 | Why can a running service still be unusable?
It may not be reachable, may fail authentication or may lack access to its dependencies. A practical client test is essential.

### 45 | What is a useful change record?
It describes initial symptom, supporting evidence, single change, acceptance checks, rollback and the person or role responsible.

### 46 | Why set separate backup credentials?
A primary server compromise should not automatically grant authority to erase all backups. Use delegated rights and test the independent recovery path.

### 47 | Why inventory Hyper-V virtual switches before change?
Switch scope decides which VMs can contact which networks. A wrong external switch can accidentally expose a training DHCP server.

### 48 | What purpose does the IIS application pool serve?
It supplies a process and identity boundary for web applications. Isolate identities and set authorized access to content and dependencies.

### 49 | How can an administrator judge whether an access failure is a permissions issue?
Confirm client name resolution and TCP connectivity first, then authenticate as the affected user and test share and NTFS rights on the actual path.

### 50 | Why is a monitoring baseline more helpful than a universal CPU threshold?
Different workloads have different normal peaks. A workload baseline with timestamps provides context for identifying sustained anomalies.


## Practical exercises

1. Map the three roles in this lab.

2. Calculate the minimum for a one-socket 12-core host.

3. Choose a mode for a local GUI lesson.

4. Verify FS01 from CLIENT01.

5. Capture the difference after installing an approved feature.

6. Trace E: from host disk to filesystem.

7. Connect the two path views.

8. Predict share Read plus NTFS Modify.

9. Validate a 50 MB quota.

10. Capture restore evidence.

11. Restore a copy without overwriting the original.

12. Write a patch pilot acceptance plan.

13. Choose the tool for three tasks.

14. Build an evidence timeline.

15. Write a reversible change record.


## Exercise answers

1. DC01 provides identity and DNS, FS01 provides SMB storage, and CLIENT01 consumes the services.

2. Sixteen core licenses cover one Standard physical-core set. Two complete sets would cover three virtual OSEs if applying this model.

3. Select Desktop Experience, or use Server Core with separate compatible remote tools for that lesson.

4. Resolve its name and verify expected address, then check the approved service endpoint when configured.

5. Compare read-only inventories before and after and check the installation output for dependencies and restart requirements.

6. Identify disk, GPT partition, E: volume and NTFS. A Storage Spaces setup inserts pool and virtual disk layers.

7. The client uses `\\FS01\Finance.` On FS01, Get-SmbShare should show E:\Shares\Finance as the Path.

8. The network user can read if no other permission denies it. NTFS Modify alone cannot provide write access through a restrictive share.

9. Check the configured limit, intentionally cross it in a disposable folder, confirm event/behavior and restore ordinary lab operation.

10. Record version, destination, elapsed time, verified contents or file hash, and any ACL differences.

11. Copy the previous version to a separate path, compare file content or hash, and keep both copies until verification completes.

12. Include update applicability, maintenance window, recovery point, restart confirmation, service tests and a rollback owner.

13. Use role tools for AD GUI management, remoting for repeatable inventory, and RDP for an approved app that requires a desktop.

14. Record symptom time, compare baseline counters, attach matching events and choose one hypothesis to test.

15. Capture the starting permissions, smallest required authorized modification, and pilot and control verification steps.


## Capstone project

### Objective
Deliver a fictional finance department file service on FS01 with scoped access and demonstrated recovery.

### Implementation
1. Confirm FS01 naming, DNS and time and document the E: volume. Export role and ACL baselines. Keep an independent console path.
2. Create Finance on E:, assign Readers and Editors at the share and NTFS layers, and record inheritance. Test read and edit from CLIENT01 and verify an unrelated user is denied.
3. Apply a trial soft quota. Use disposable files to trigger the threshold, check the event, and remove those files. Document whether hard enforcement would be appropriate.
4. Back up Finance to a separate destination and restore a test file to a different folder. Compare its known hash and access. Test Previous Versions as a separate recovery path if configured.
5. Disable one intended test permission in the isolated lab. Diagnose using DNS, port/service status and effective ACL checks, then restore the recorded permission. Save before/after logs and the pilot/control results.

### Acceptance and rollback
Confirm standard-user access, control-user denial, logged quota evidence and a verified recovery file. Record patch baseline and approved remoting method. Restore the test ACL and quota, remove only the lab share after confirming sessions have ended, and retain independently verified copies of any needed data.


## Command reference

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


## Glossary

CAL | Client Access License for eligible access under the applicable agreement.

OSE | Physical or virtual operating system environment.

Server Core | Installation option without the full desktop interface.

Role service | Component implementing a specific part of a server role.

GPT | GUID Partition Table used to define disk partitions.

NTFS | Filesystem used by the lab for access control and file services.

ReFS | Resilient File System with workload-specific capabilities.

SMB | Server Message Block, the Windows file sharing protocol used here.

UNC | Network path that identifies a server and share.

FSRM | File Server Resource Manager for quotas, screens and reports.

VSS | Volume Shadow Copy Service for point-in-time snapshots.

RPO / RTO | Acceptable data loss in time and target service restoration time.

WSUS | Windows Server Update Services, a deprecated supported role on Server 2025.

WinRM | Windows Remote Management, the Windows WS-Management implementation.


## Official references and related courses

- [Microsoft VAMT proxy activation for isolated labs](https://learn.microsoft.com/en-us/windows/deployment/volume-activation/scenario-proxy-activation-vamt)
- [Windows Server 2025 documentation](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2025)
- [Windows Server 2025 Licensing Guidance](https://www.microsoft.com/licensing/guidance/Windows-Server-2025)
- [ReFS overview](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview)
- [SMB overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [FSRM overview](https://learn.microsoft.com/en-us/windows-server/storage/fsrm/fsrm-overview)
- [wbadmin command reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin)
- [WSUS overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus)
- [Active Directory in 15 Days](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days)
- [DHCP Server course](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/tree/main/Bonus-01-DHCP-Server)
- [DNS Server course](https://github.com/nisarnis-prog/Learn-Active-Directory-in-15-Days/tree/main/Bonus-02-DNS-Server)
- [Networking in 15 Days](https://github.com/nisarnis-prog/Learn-Networking-from-Scratch-in-15-Days)
