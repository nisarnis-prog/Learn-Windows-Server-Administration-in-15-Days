# Day 02 | Windows Server Editions and Licensing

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
