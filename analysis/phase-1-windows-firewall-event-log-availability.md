# Phase 1 — Windows Firewall Event Log Availability

## Objective
Identify available Windows Firewall and Base Filtering Engine event channels without changing system configuration.

## Command and observed results
Command:
```powershell
Get-WinEvent -ListLog * |
Where-Object { $_.LogName -match "Firewall|Filtering" } |
Format-Table LogName,IsEnabled,RecordCount
```

Observed channels:

| Event channel | Enabled | Record count |
|---|---:|---:|
| Microsoft-Windows-Windows Firewall With Advanced Security/FirewallVerbose | False | Not reported |
| Microsoft-Windows-Windows Firewall With Advanced Security/FirewallDiagnostics | True | 101 |
| Microsoft-Windows-Windows Firewall With Advanced Security/Firewall | True | 1218 |
| Microsoft-Windows-Windows Firewall With Advanced Security/ConnectionSecurityVerbose | False | Not reported |
| Microsoft-Windows-Windows Firewall With Advanced Security/ConnectionSecurity | True | 0 |
| Microsoft-Windows-Base-Filtering-Engine-Resource-Flows/Operational | False | Not reported |
| Microsoft-Windows-Base-Filtering-Engine-Connections/Operational | False | Not reported |

## Analysis
1. The Windows Firewall main event channel is enabled and currently contains 1218 records.
2. The FirewallDiagnostics channel is enabled and contains 101 records.
3. The ConnectionSecurity channel is enabled but contains zero records at the time of inspection.
4. The verbose Firewall and ConnectionSecurity channels and both listed Base Filtering Engine Operational channels are disabled.
5. These counts establish that event records are available in the enabled channels, but they do not establish that a record corresponds to the Kali-to-VMnet8 scan or that every allowed/blocked connection is audited.
6. Windows Firewall text logging (`pfirewall.log`) remains disabled for all profiles. Event-channel logging and text-file logging are separate mechanisms.

## Conclusion
Read-only inspection found enabled Windows Firewall and FirewallDiagnostics event channels with existing records. Their event contents and timestamps must be examined before attributing any event to the lab scan. No logging configuration was changed.

## Next validation
Inspect recent records from the enabled Firewall and FirewallDiagnostics channels, including timestamp, event ID, and message. Correlate only records whose details and timestamps support the attribution; do not infer a connection outcome from record counts alone.
