# Checking Firewall Logs and Audit Events

I checked whether Windows Firewall was recording allowed or blocked connections and whether Windows had connection-audit events for the scan.

## 1. Check firewall text logging

Command:

```powershell
Get-NetFirewallProfile |
Format-List Name,LogAllowed,LogBlocked,LogFileName
```

For Domain, Private, and Public profiles, both `LogAllowed` and `LogBlocked` were set to `False`.

The configured log path was:

```text
%systemroot%\system32\LogFiles\Firewall\pfirewall.log
```

A `Test-Path` check returned `False`, so the log file was not present at the time I checked. This is a logging gap. It does not mean that the firewall was not processing network traffic.

The Private profile's maximum log size was 4096 KB.

## 2. Check event channels

I reviewed the available firewall-related event channels. The results included:

- FirewallVerbose — disabled
- FirewallDiagnostics — enabled, 101 records
- Firewall — enabled, 1218 records
- ConnectionSecurityVerbose — disabled
- ConnectionSecurity — enabled, 0 records
- Base-Filtering-Engine Resource-Flows Operational — disabled
- Base-Filtering-Engine Connections Operational — disabled

The number of records alone does not show that an event was caused by my Nmap scan.

## 3. Review recent Firewall events

In the 15 recent records I reviewed, I saw these events:

- Event 2097 at 20:45:35 on 22 December 2026 showed four Copilot-named firewall rules being added. The rules included outbound Allow, outbound Block, and inbound Block actions.
- Event 2006 at the same time showed four corresponding Copilot rules being deleted.
- Event 2002 at 20:25:31 and 20:25:34 showed the current profile changing to Public and then Private.
- Event 2010 showed network profile changes for the adapter named `wireless_32768`. This was the Wi-Fi adapter, not VMnet8.

These were firewall configuration or network-profile events. They were not connection records for ports 902 or 912. The Copilot rule events do not, by themselves, show malicious activity.

## 4. Review FirewallDiagnostics

The latest 20 records I checked were Event ID 0, Level 4. Their message was `FwThreadWaitTimeAndHoldTimeForFwLock`, with caller `MPSSVC`.

The records did not show the Kali source address, Windows destination address, ports 902 or 912, or an allow/block decision for the scan. I cannot connect these records to the Nmap activity.

The latest record shown was at 17:49:53, before the 20:45:35 rule events.

## 5. Check Windows Filtering Platform audit events

I checked Security events 5156 and 5157 for the previous 24 hours. The query returned no matching events.

I then checked the audit policy:

```powershell
auditpol /get /subcategory:"Filtering Platform Connection"
```

The result was `No Auditing`.

Since connection auditing was disabled, Windows may not have created those events. Their absence does not prove that no connections happened.

## Result

At the time of this investigation, Windows Firewall text logging and Filtering Platform Connection auditing were disabled. The event records I reviewed did not show a direct allow or block decision for my Kali probes.

I did not change the logging or audit settings during this investigation.
