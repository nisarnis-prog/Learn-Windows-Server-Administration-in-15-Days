# Day 11 | Shadow Copies and Previous Versions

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
