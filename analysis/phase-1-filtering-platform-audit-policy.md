# Phase 1 — Filtering Platform Connection Audit Policy

## Objective
Read the current Windows audit policy for Filtering Platform Connection to explain the absence of Security events 5156/5157 in the preceding query.

## Command and observed result
Command:
```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
```

Observed:
```text
System audit policy
Category/Subcategory                      Setting
Object Access
  Filtering Platform Connection           No Auditing
```

## Analysis
1. Windows audit policy reports `No Auditing` for the Filtering Platform Connection subcategory.
2. This provides a direct explanation for why connection permit/block auditing events may not have been generated under this subcategory.
3. The earlier query found no Security events 5156 or 5157 in the preceding 24 hours. With this subcategory set to No Auditing, absence of those events is expected and cannot be used to infer that no connections occurred.
4. This setting does not affect the separate Windows Firewall text-log settings; those were also found disabled for allowed and blocked connections.
5. No audit policy changes were made.

## Conclusion
Connection-level WFP auditing is disabled (`No Auditing`). The investigation currently lacks this source of Windows Security event telemetry for permitted and blocked connections. This is a visibility limitation, not evidence of no traffic or malicious activity.

## Next step
Keep the system unchanged. Use the existing Nmap and Wireshark observations as the primary evidence for the controlled lab traffic, and record their exact timestamps if available. If additional Windows auditing is desired later, obtain explicit approval before enabling it and document the change and restoration plan.
