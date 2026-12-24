# Checking the VMnet8 Network Profile

I checked the network profile assigned to the VMware VMnet8 adapter because the VMware Authd firewall rules were enabled only for Domain and Private profiles.

## Commands used

```powershell
Get-NetAdapter -Name "VMware Network Adapter VMnet8" |
Format-List Name,InterfaceIndex,Status

Get-NetConnectionProfile |
Format-Table InterfaceAlias,InterfaceIndex,NetworkCategory
```

## What the commands returned

- VMware Network Adapter VMnet8 was Up, with InterfaceIndex 11.
- Wi-Fi had InterfaceIndex 8 and was marked Private.
- The profile list did not show an entry for VMnet8.
- A separate query for InterfaceIndex 11 also returned no MSFT_NetConnectionProfile object.

## What this means

Windows showed that the VMnet8 adapter was active, but it did not return a NetworkCategory for that adapter in the queries I ran.

The Wi-Fi adapter being Private does not mean VMnet8 is also Private. I cannot confirm from this output whether the Domain or Private VMware Authd firewall rule applied to the traffic from Kali.

## Conclusion

I confirmed that VMnet8 was Up and Wi-Fi was Private. I could not confirm VMnet8's network profile or the exact firewall rule that permitted the Kali probes.

I did not change any network profile or firewall setting.
