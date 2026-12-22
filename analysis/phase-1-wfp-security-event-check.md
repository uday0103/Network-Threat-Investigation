# Phase 1 — Windows Filtering Platform Security Event Check

## Objective
Check the Windows Security event log for Windows Filtering Platform connection-permit and connection-block events (5156 and 5157) within the preceding 24 hours.

## Command and observed result
Command:
```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 5156,5157
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 30 |
Format-List TimeCreated,Id,Message
```

Observed result:
- `Get-WinEvent`: No events were found that match the specified selection criteria.

## Analysis
1. The query returned no Security log records with Event IDs 5156 or 5157 in the specified 24-hour window.
2. This does not establish that no network connections occurred. The relevant Windows Filtering Platform auditing subcategory may not have been enabled, records may not have been generated, or records may not be available in the queried time range.
3. No conclusion can be drawn about whether the Kali-to-Windows TCP 902/912 traffic was permitted or blocked from this empty query.
4. The result is a telemetry limitation, not evidence of malicious activity or absence of traffic.

## Conclusion
No matching WFP connection permit/block events were found in the Security log for the preceding 24 hours. Connection-level Security auditing evidence is currently unavailable from this query.

## Next validation
Read the current audit policy for the Filtering Platform Connection subcategory without changing it:
```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
```
Record the result before deciding whether additional auditing is appropriate. Do not enable auditing without the user's explicit approval.
