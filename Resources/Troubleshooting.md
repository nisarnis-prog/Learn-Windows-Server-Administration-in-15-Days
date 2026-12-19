# Troubleshooting scenarios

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
