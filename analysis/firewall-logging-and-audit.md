# Windows Firewall Logging, Events, and Audit Review

## Text logging baseline
Command:
```powershell
Get-NetFirewallProfile |
Format-List Name,LogAllowed,LogBlocked,LogFileName
```
Domain, Private, and Public profiles all reported `LogAllowed=False` and `LogBlocked=False`. Configured path: `%systemroot%\system32\LogFiles\Firewall\pfirewall.log`. A prior `Test-Path` check returned False. Private profile maximum log size was 4096 KB. This is a visibility gap, not evidence that the firewall did not process traffic.

## Event channel availability
Read-only inspection found:
- FirewallVerbose: disabled
- FirewallDiagnostics: enabled, 101 records
- Firewall: enabled, 1218 records
- ConnectionSecurityVerbose: disabled
- ConnectionSecurity: enabled, 0 records
- Base-Filtering-Engine Resource-Flows Operational: disabled
- Base-Filtering-Engine Connections Operational: disabled

Record counts do not establish that an event corresponds to the Kali scan.

## Recent Firewall channel review
The reviewed recent 15 records included:
- Event 2097 at 2026-12-22 20:45:35: four Copilot-named rules added (two outbound Allow, one outbound Block, one inbound Block), profiles Private/Domain/Public; Origin Local; Active Yes; Protocol Any; modifying application shown as `C:\Windows\System32\svchost.exe`.
- Event 2006 at the same time: four corresponding Copilot rules deleted. The output did not establish why they were added/deleted.
- Event 2002 at 20:25:31 and 20:25:34: current profile changed to Public and then Private.
- Event 2010: network profile transitions for adapter `wireless_32768`, GUID `{3eddc701-d47b-4ebf-a98c-69673e5d2855}`; these refer to Wi-Fi based on the adapter name, not VMnet8.

These are configuration/profile events, not individual TCP connection decisions for ports 902/912. The Copilot rule lifecycle events do not establish malicious activity.

## FirewallDiagnostics review
The latest 20 reviewed records were Event ID 0, Level 4, message `FwThreadWaitTimeAndHoldTimeForFwLock`, caller `MPSSVC`, with functions including `FwDynDataAddressUpdate` and `FwDynQueryUserNotifyCallback`. They did not contain the scan's source/destination IPs, ports, VMware process path, or connection decision. The latest shown record (17:49:53) preceded the 20:45:35 rule events. No root cause or attack inference is supported.

## WFP Security audit
A query for Security events 5156 and 5157 over the preceding 24 hours returned no matching events. The audit policy query:
```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
```
reported `No Auditing`. This explains why those connection auditing events may not have been generated. Their absence cannot be used to infer that no connections occurred.

## Conclusion and change control
Windows Firewall text logging and Filtering Platform Connection auditing were disabled at the time checked. Existing event channels did not provide direct connection-level evidence for the Kali probes. No firewall logging or audit policy settings were changed.
