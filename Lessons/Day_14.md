# Day 14 | Event Viewer and Performance Monitoring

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
