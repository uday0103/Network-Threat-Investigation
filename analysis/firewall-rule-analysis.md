# Checking Windows Firewall Rules

I checked the active Windows Firewall settings and looked for inbound rules related to VMware Authd.

## 1. Check the active firewall profiles

Command:

```powershell
Get-NetFirewallProfile -PolicyStore ActiveStore |
Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction
```

The output showed:

| Profile | Enabled | Inbound default | Outbound default |
|---|---:|---|---|
| Domain | True | Block | Allow |
| Private | True | Block | Allow |
| Public | True | Block | Allow |

The default inbound action was Block for all three profiles. This does not mean every inbound connection is blocked, because a specific Allow rule can still permit traffic when it applies.

## 2. Find VMware inbound rules

I used:

```powershell
Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound |
Where-Object {$_.DisplayName -match "VMware"} |
Format-Table DisplayName,Action,Profile
```

I found two enabled rules:

- **VMware Authd Service** — Allow — Domain
- **VMware Authd Service (private)** — Allow — Private

I also checked their filters. Both rules referred to:

```text
C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe
```

| Filter | Domain rule | Private rule |
|---|---|---|
| Remote address | Any | LocalSubnet |
| Protocol | Any | Any |
| Local port | Any | Any |
| Remote port | Any | Any |
| Local address | Any | Any |
| Interface alias | Any | Any |

These rules are linked to the VMware Authd program. Their port filters are set to Any, not only ports 902 and 912.

## 3. Check which profile VMnet8 uses

The Wi-Fi adapter was shown as Private (InterfaceIndex 8). The VMware VMnet8 adapter was Up (InterfaceIndex 11), but `Get-NetConnectionProfile` did not return a profile for VMnet8.

I cannot use the Wi-Fi profile result to decide which profile applies to VMnet8. Because of this, I could not confirm whether the Domain or Private VMware rule applied to the traffic I scanned.

## Result

Nmap and Wireshark showed that the Kali VM could reach ports 902 and 912 over the VMware virtual network. The exact firewall rule that allowed the traffic is still unknown.

I did not change any firewall settings during this check. I also did not test access from a physical LAN or the public internet.
