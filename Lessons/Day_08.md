# Day 08 | NTFS vs Share Permissions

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
