# Interview questions and answers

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
