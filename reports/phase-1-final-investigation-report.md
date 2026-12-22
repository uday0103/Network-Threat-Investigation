# Phase 1 Final Report: VMware Authentication Daemon Exposure Review

## 1. Executive summary

A controlled investigation was performed from a Kali Linux VM against the Windows host's VMware NAT interface at `192.168.215.1`. TCP ports 902 and 912 responded to Nmap SYN probes. Windows-side checks identified listeners on both ports owned by `vmware-authd.exe` (PID 4580). Enabled inbound VMware firewall Allow rules were found for Domain and Private profiles.

The effective Windows Firewall baseline showed all three profiles enabled, with default inbound Block and default outbound Allow. However, the NetworkCategory for the VMnet8 adapter was not returned by the collected profile query. The evidence therefore does not establish which VMware rule matched the observed traffic.

The investigation confirms TCP-level reachability from the Kali VM over the VMware virtual network. It does not establish successful authentication, exploitation, physical LAN exposure, or public internet exposure.

## 2. Scope and environment

- Scanner: Kali Linux VM, `192.168.215.128/24`
- Target: Windows host VMware VMnet8 address, `192.168.215.1/24`
- VMware NAT gateway: `192.168.215.2`
- Windows VMnet8 adapter: InterfaceIndex 11, Status Up
- Wi-Fi adapter: `192.168.1.9/24`, InterfaceIndex 8, NetworkCategory Private
- Tested services: TCP 902 and TCP 912
- Scope: owned local VMware lab only

## 3. Methodology

1. Discover the Windows VMnet8 address from Kali using Nmap host discovery.
2. Enumerate TCP services on the target.
3. Validate Windows TCP listeners and owning process.
4. Inspect enabled inbound VMware firewall rules and their filters.
5. Review effective Windows Firewall profile settings.
6. Review firewall logging, event channels, and Filtering Platform audit policy.
7. Repeat the Nmap scan and capture the TCP exchange in Wireshark.
8. Correlate the observations and record limitations.

## 4. Findings

### Finding 1 — TCP ports 902 and 912 respond from Kali

Nmap host discovery identified `192.168.215.1` as up. Service enumeration identified:
- `902/tcp` open, VMware Authentication Daemon fingerprint
- `912/tcp` open, VMware Authentication Daemon fingerprint

A timestamped rescan repeated the same result. The raw rescan output is stored at `evidence/phase1-vmware-authd-rescan.txt`.

### Finding 2 — Windows listeners are attributed to vmware-authd.exe

Windows PowerShell showed listeners on `0.0.0.0:902` and `0.0.0.0:912`, both owned by PID 4580. Process lookup identified PID 4580 as `vmware-authd`.

Listening on `0.0.0.0` means the process is bound to all local IPv4 interfaces; it does not by itself prove reachability from every network. Actual reachability depends on routing, firewall policy, and other controls.

### Finding 3 — VMware inbound Allow rules exist

Two enabled inbound VMware rules were identified:
- VMware Authd Service — Allow — Domain
- VMware Authd Service (private) — Allow — Private

Filter inspection found:
- Domain rule: RemoteAddress Any
- Private rule: RemoteAddress LocalSubnet
- Both rules: Protocol Any, LocalPort Any, RemotePort Any, LocalAddress Any
- Both rules: InterfaceAlias Any

These are application-specific rules for the VMware Authd executable. Their port filters are not restricted to TCP 902 and 912.

### Finding 4 — Effective firewall profile baseline

The ActiveStore query showed:
- Domain: enabled, inbound Block, outbound Allow
- Private: enabled, inbound Block, outbound Allow
- Public: enabled, inbound Block, outbound Allow

An inbound default Block policy can coexist with explicit inbound Allow rules.

### Finding 5 — VMnet8 profile applicability remains unresolved

The VMnet8 adapter (InterfaceIndex 11) was Up. `Get-NetConnectionProfile` returned only Wi-Fi (InterfaceIndex 8, Private) and no VMnet8 profile entry. A query specifically for InterfaceIndex 11 also returned no profile object.

It is not valid to infer that VMnet8 uses the Wi-Fi Private profile. The evidence does not establish whether the Domain or Private VMware Authd rule was applicable to the VMnet8 traffic at scan time.

### Finding 6 — Firewall telemetry limitations

Windows Firewall text logging was disabled for allowed and blocked connections on all profiles, and the configured log file was absent at the time checked.

The Filtering Platform Connection audit subcategory was set to No Auditing. A query for Security events 5156 and 5157 over the reviewed period returned no events. This absence cannot be interpreted as proof that no connections occurred.

Firewall event and diagnostics reviews did not establish a specific allow/block event for the Kali probes.

### Finding 7 — Packet-level confirmation

The supplied Wireshark PCAPNG contained 16 packets, including six TCP packets in the tested sequence:
1. Kali SYN to Windows TCP 902
2. Windows SYN-ACK from TCP 902
3. Kali RST
4. Kali SYN to Windows TCP 912
5. Windows SYN-ACK from TCP 912
6. Kali RST

The capture reported zero dropped packets. This sequence is consistent with an Nmap TCP SYN scan. The scanner reset the half-open connections rather than completing the TCP three-way handshake.

## 5. Security assessment

The VMware Authentication Daemon was reachable from the Kali VM over the VMware virtual network during the test. The service's listeners and the VMware-specific inbound Allow rules deserve configuration review.

The evidence is insufficient to conclude that the service is exposed to the physical LAN or public internet. It is also insufficient to identify the exact firewall rule that permitted the observed traffic.

## 6. Recommendations

1. Confirm whether VMware Authd is required for the user's intended VMware Workstation workflows.
2. If the service is not required, follow VMware's supported configuration guidance to disable or restrict it; validate operational impact before making changes.
3. Review VMware Authd firewall rules and restrict their scope to the minimum required application, protocol, ports, profiles, interfaces, and remote addresses where supported and appropriate.
4. Resolve the VMnet8 profile classification using supported VMware/Windows configuration information before making profile-specific conclusions.
5. If operationally approved, enable appropriate firewall logging or auditing for a controlled validation window, then restore the approved baseline. No logging or audit settings were changed during this investigation.
6. Repeat the controlled scan after any approved configuration change and compare packet and host evidence.

## 7. Limitations

- Testing was performed from one Kali VM on the VMware NAT virtual network.
- No test from an external physical LAN host or the public internet was performed.
- No authentication attempt, exploitation, or vulnerability validation was performed.
- The exact matching Windows Firewall rule was not identified.
- VMnet8 NetworkCategory was not returned by the collected query.
- Screenshots are supplementary and are not required to support the documented command outputs and packet analysis.

## 8. Evidence index

- `evidence/phase1-vmware-authd-rescan.txt` — timestamped Nmap rescan output
- `analysis/phase-1-host-discovery-and-service-enumeration.md` — initial host and service discovery
- `analysis/phase-1-windows-listener-validation.md` — Windows listener and process attribution
- `analysis/phase-1-vmware-firewall-rule-scope.md` — VMware firewall rule scope
- `analysis/phase-1-effective-windows-firewall-profile-baseline.md` — effective profile baseline
- `analysis/phase-1-vmnet8-firewall-profile-correlation.md` — VMnet8 profile limitation
- `analysis/phase-1-vmware-authd-tcp-syn-packet-analysis.md` — packet-level SYN scan analysis

## 9. Conclusion

Phase 1 evidence collection and analysis for the scoped VMware lab review is complete. The principal finding is TCP reachability of VMware Authd ports 902 and 912 from the Kali VM. The exact firewall rule applicability and any exposure beyond the VMware virtual network remain unverified.
