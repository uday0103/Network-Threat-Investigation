# Windows Firewall Rule and Effective Policy Analysis

## Effective profile baseline
Command:
```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
```

Observed:

| Profile | Enabled | Default inbound | Default outbound |
|---|---:|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

A default inbound Block policy can coexist with explicit applicable inbound Allow rules.

## VMware inbound rules
Commands:
```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
Where-Object {$_.DisplayName -match "VMware"} |
Format-Table DisplayName,Action,Profile
```

Observed enabled rules:
- VMware Authd Service — Allow — Domain
- VMware Authd Service (private) — Allow — Private

Filter inspection reported:

| Filter | Domain rule | Private rule |
|---|---|---|
| Program | `C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe` | Same |
| InterfaceAlias | Any | Any |
| LocalAddress | Any | Any |
| RemoteAddress | Any | LocalSubnet |
| Protocol | Any | Any |
| LocalPort | Any | Any |
| RemotePort | Any | Any |

These are application-specific rules, but their port filters are not limited to TCP 902/912. The Domain rule has RemoteAddress Any; the Private rule is limited to LocalSubnet. Their applicability depends on profile and other effective conditions.

## Network profiles and VMnet8
The Wi-Fi adapter was reported as Private (InterfaceIndex 8). VMware Network Adapter VMnet8 was Up (InterfaceIndex 11), but `Get-NetConnectionProfile` did not return a profile object for InterfaceIndex 11. Do not infer VMnet8's profile from Wi-Fi. Therefore, the evidence does not establish which VMware rule matched the observed traffic.

## Assessment
Nmap and Wireshark establish TCP reachability from the Kali VM on the VMware virtual network. The profile/rule path that permitted the probes remains unconfirmed. No public internet or physical LAN exposure has been demonstrated. No firewall configuration was changed during this investigation.
