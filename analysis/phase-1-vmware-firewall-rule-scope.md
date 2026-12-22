# Phase 1: VMware Firewall Rule Scope Inspection

## Objective

Inspect the port, address, and application filters for the enabled inbound VMware Authd firewall rules.

## Commands

```powershell
$rules = Get-NetFirewallRule -Enabled True -Direction Inbound |
Where-Object { $_.DisplayName -match "VMware" }

foreach ($rule in $rules) {
    Write-Host "`nRULE:" $rule.DisplayName
    $rule | Get-NetFirewallPortFilter | Format-List Protocol,LocalPort,RemotePort
    $rule | Get-NetFirewallAddressFilter | Format-List LocalAddress,RemoteAddress
    $rule | Get-NetFirewallApplicationFilter | Format-List Program
}
```

## Observed results

### Rule: VMware Authd Service

- Protocol: Any
- Local port: Any
- Remote port: Any
- Local address: Any
- Remote address: Any
- Program: `C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe`

### Rule: VMware Authd Service (private)

- Protocol: Any
- Local port: Any
- Remote port: Any
- Local address: Any
- Remote address: `LocalSubnet`
- Program: `C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe`

## Interpretation

Both rules are application-specific inbound Allow rules for the VMware Authentication Daemon executable.

The Domain rule's displayed address filters are unrestricted (`Any`) and its port filter is also `Any`. The Private rule's remote address filter is `LocalSubnet`, while its port filter is `Any`.

These are not explicit TCP 902/912-only rules: the port filter reports Protocol Any and LocalPort Any. They apply to traffic matching the specified application and other rule conditions. Actual reachability also depends on the active network profile, effective firewall policy, interface and service behavior.

## Security assessment

- The Domain rule appears broader in remote-address scope than the Private rule.
- The Private rule restricts remote addresses to LocalSubnet.
- Both rules are limited to the VMware Authd executable.
- The presence of a broad rule is an exposure consideration, not proof of an exploitable vulnerability.
- Do not modify or disable these rules during evidence collection without assessing VMware Workstation dependencies and obtaining authorization.

## Remaining validation

- Determine the active network category/profile for the VMnet8 adapter and the physical Wi-Fi adapter.
- Inspect the effective firewall policy and rule source/override settings.
- Confirm whether the Domain rule is applicable in this environment.
- Verify the executable's digital signature and service configuration.
- If needed, validate reachability from a separate authorized lab host while monitoring Windows Firewall logs.

## Conclusion

The firewall rules permit inbound traffic to the VMware Authd executable under their respective profile and address conditions. The Private rule is scoped to LocalSubnet; the Domain rule has RemoteAddress Any. Neither rule is restricted to only ports 902 and 912 in the inspected port filter. Further context is required to determine actual exposure.
