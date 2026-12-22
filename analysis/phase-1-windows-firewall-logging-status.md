# Phase 1 — Windows Firewall Logging Configuration

## Objective
Determine whether Windows Defender Firewall text logging is enabled for allowed and blocked connections across the three firewall profiles.

## Command and observed results
Command:
```powershell
Get-NetFirewallProfile |
Format-List Name,LogAllowed,LogBlocked,LogFileName
```

Observed:
- Domain: LogAllowed=False; LogBlocked=False
- Private: LogAllowed=False; LogBlocked=False
- Public: LogAllowed=False; LogBlocked=False
- LogFileName for all profiles: `%systemroot%\system32\LogFiles\Firewall\pfirewall.log`

## Analysis
1. Text logging for both allowed and blocked connections is disabled in the Domain, Private, and Public profiles at the time of inspection.
2. The configured log path is `C:\Windows\System32\LogFiles\Firewall\pfirewall.log` after expanding `%systemroot%` on a typical Windows installation. The command reports the configured path, not whether the file exists or contains records.
3. Because allowed/blocked text logging is disabled in all profiles, absence of entries in this text log cannot be used to conclude that no traffic was allowed or blocked.
4. Earlier Nmap evidence independently showed TCP 902 and 912 reachable from the Kali VM on the VMware NAT subnet at scan time. The current firewall logging configuration does not identify which rule permitted that traffic.

## Conclusion
Windows Firewall text logging for allowed and blocked connections is disabled across all three profiles. This is a logging-visibility gap for this investigation, not evidence that the firewall did not process the traffic.

## Next validation
Before changing configuration, inspect whether the configured log file already exists and record its metadata. If additional firewall logging is needed, enable only the necessary profile(s) for a controlled test, document the change, and restore the original settings after evidence collection.
