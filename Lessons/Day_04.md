# Day 04 | Initial Server Configuration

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
