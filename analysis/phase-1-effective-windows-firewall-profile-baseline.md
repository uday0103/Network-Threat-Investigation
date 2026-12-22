# Phase 1: Effective Windows Firewall Profile Baseline

## Collection

The following command was run in an elevated Windows PowerShell session:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
```

## Observed output

| Profile | Enabled | Default inbound action | Default outbound action |
|---|---:|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

## Analysis

The ActiveStore output confirms that all three Windows Firewall profiles are enabled. The effective default inbound action is Block and the effective default outbound action is Allow for Domain, Private, and Public profiles.

A default inbound Block policy does not mean every inbound connection is blocked. Explicit applicable inbound Allow rules can permit traffic. The previously observed enabled VMware Authd rules are scoped to the Domain and Private profiles. The Domain rule has RemoteAddress Any; the Private rule has RemoteAddress LocalSubnet. Earlier filter inspection showed Protocol Any and LocalPort Any for both rules.

## Correlation with the lab scan

The Kali VM previously received SYN-ACK responses from Windows VMnet8 address `192.168.215.1` on TCP ports 902 and 912. This confirms TCP-level reachability from the Kali VM at the time of testing.

The ActiveStore profile baseline alone does not establish which firewall rule matched those packets. In particular, the VMnet8 adapter did not return a NetworkCategory through the earlier `Get-NetConnectionProfile -InterfaceIndex 11` query. Therefore, the applicable firewall profile for that interface remains unconfirmed by the available evidence.

## Conclusion and limitations

- Confirmed: all three firewall profiles are enabled.
- Confirmed: effective default inbound policy is Block for all three profiles.
- Confirmed: effective default outbound policy is Allow for all three profiles.
- Confirmed: enabled VMware Authd inbound Allow rules exist for Domain and Private profiles.
- Not established: which rule, if any, permitted the observed Kali-to-Windows probes.
- Not established: exposure from the physical LAN or public internet.

No firewall configuration was changed during this collection.
