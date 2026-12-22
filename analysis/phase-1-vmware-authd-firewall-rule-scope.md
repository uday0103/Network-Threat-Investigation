# Phase 1 — VMware Authd Firewall Rule Scope

## Objective
Inspect the enabled inbound VMware Authd firewall rules in ActiveStore for interface, address, and port restrictions.

## Evidence collected
The user ran `Get-NetFirewallRule -PolicyStore ActiveStore -Enabled True -Direction Inbound`, filtered for VMware-named rules, then inspected each rule with `Get-NetFirewallInterfaceFilter`, `Get-NetFirewallAddressFilter`, and `Get-NetFirewallPortFilter`.

### Rule: VMware Authd Service
- Enabled: True
- Direction: Inbound
- Action: Allow
- Profile: Domain
- InterfaceAlias: Any
- LocalAddress: Any
- RemoteAddress: Any
- Protocol: Any
- LocalPort: Any
- RemotePort: Any

### Rule: VMware Authd Service (private)
- Enabled: True
- Direction: Inbound
- Action: Allow
- Profile: Private
- InterfaceAlias: Any
- LocalAddress: Any
- RemoteAddress: LocalSubnet
- Protocol: Any
- LocalPort: Any
- RemotePort: Any

## Analysis
1. Neither rule has an interface alias restriction; both report `InterfaceAlias: Any`.
2. The Domain rule has no remote-address restriction in the inspected filter (`RemoteAddress: Any`).
3. The Private rule limits remote addresses to `LocalSubnet`.
4. Both rules show `Protocol: Any` and `LocalPort: Any`, so the rule filters are not explicitly limited to TCP ports 902 and 912. These are application-associated rules; the earlier application-filter inspection identified `vmware-authd.exe` as the program.
5. The rules are profile-scoped: one is Domain and one is Private. The VMnet8 adapter did not return an `MSFT_NetConnectionProfile` object when queried by InterfaceIndex 11, so the profile applicable to VMnet8 remains unconfirmed.
6. Earlier Nmap evidence from Kali on the VMnet8 subnet identified TCP 902 and 912 as open on the Windows VMnet8 address. This establishes reachability from that lab vantage point at scan time, but does not by itself identify which firewall rule permitted the traffic or establish internet exposure.

## Conclusion
The enabled VMware Authd rules apply to Any interface according to their interface filters. The Domain rule permits Any remote address in its address filter, while the Private rule is restricted to LocalSubnet. Neither rule's port filter is limited to 902/912. The exact profile/rule path for the observed VMnet8 traffic remains unresolved; do not infer internet exposure.

## Recommended next validation
Correlate Windows Filtering Platform/firewall logging with a controlled connection from Kali to TCP 902 and 912, and inspect the applicable rule/profile and event details. Do not change firewall policy during evidence collection.
