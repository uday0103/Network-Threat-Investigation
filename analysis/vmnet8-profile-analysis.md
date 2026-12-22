# VMnet8 Network Profile Correlation

## Commands
```powershell
Get-NetAdapter -Name "VMware Network Adapter VMnet8" |
Format-List Name,InterfaceIndex,Status

Get-NetConnectionProfile |
Format-Table InterfaceAlias,InterfaceIndex,NetworkCategory
```

## Observed output
- VMware Network Adapter VMnet8: InterfaceIndex 11, Status Up.
- Wi-Fi: InterfaceIndex 8, NetworkCategory Private.
- No VMnet8 entry was returned by `Get-NetConnectionProfile`.
- A separate query for InterfaceIndex 11 also returned no MSFT_NetConnectionProfile object.

## Analysis
VMnet8 is operational at the adapter layer. Windows did not return a NetworkCategory for it in the collected query. Wi-Fi's Private category must not be assumed to apply to VMnet8.

Previously observed VMware Authd rules are scoped to Domain and Private profiles. Since the VMnet8 category was not returned, the evidence does not establish whether either profile-specific rule applied to the VMnet8 traffic at scan time.

## Conclusion
Confirmed: VMnet8 is Up and Wi-Fi is Private. Not established: VMnet8 NetworkCategory or the exact firewall rule that permitted the Kali probes. No firewall settings or network profiles were changed.
