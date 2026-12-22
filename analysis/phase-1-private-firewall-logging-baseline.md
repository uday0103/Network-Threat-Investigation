# Phase 1 — Private Firewall Logging Baseline

## Objective
Record the Private profile's existing Windows Defender Firewall text-logging settings before any optional temporary logging change.

## Command and observed result
Command:
```powershell
Get-NetFirewallProfile -Name Private |
Format-List Name,LogAllowed,LogBlocked,LogMaxSizeKilobytes
```

Observed:
- Name: Private
- LogAllowed: False
- LogBlocked: False
- LogMaxSizeKilobytes: 4096

Earlier file check:
- Configured path: `%SystemRoot%\System32\LogFiles\Firewall\pfirewall.log`
- `Test-Path` returned False.

## Analysis
The Private profile has allowed-connection and blocked-connection text logging disabled. Its configured maximum log size is 4096 KB. The expected log file did not exist at the configured path when checked. This is a logging baseline only; it does not establish which firewall profile applies to VMnet8 or which rule allowed the previously observed traffic.

## Change control
No firewall logging settings were changed during this validation. Preserve this baseline if temporary logging is enabled for a controlled test, and restore the original values afterward.
