# Day 09 | File Server Resource Manager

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
