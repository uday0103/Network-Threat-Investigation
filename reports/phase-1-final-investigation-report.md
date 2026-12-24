# Phase 1 Report: Checking VMware Authd Ports 902 and 912

## 1. Summary

I ran a network check from my Kali Linux VM against the Windows host's VMware NAT address, `192.168.215.1`.

Nmap found TCP ports 902 and 912 open. I then checked Windows and found that both ports were being used by the `vmware-authd.exe` process (PID 4580). I also found enabled inbound VMware Authd Allow rules for the Domain and Private firewall profiles.

All three Windows Firewall profiles were enabled. Their default inbound action was Block and their default outbound action was Allow.

I could not confirm which firewall profile applied to VMnet8 because Windows did not return a NetworkCategory for that adapter in the commands I ran. Wireshark showed the same TCP response pattern that Nmap had reported.

The result of this test is limited: the Kali VM could reach ports 902 and 912 over the VMware virtual network. I did not prove that these ports were reachable from the physical LAN or the internet. I did not try to log in or exploit the service.

## 2. Lab setup and scope

| Item | Details |
|---|---|
| Scanner | Kali Linux VM |
| Kali address | `192.168.215.128/24` |
| Target | Windows host |
| Windows VMnet8 address | `192.168.215.1/24` |
| VMware NAT gateway | `192.168.215.2` |
| VMnet8 adapter | InterfaceIndex 11, Status Up |
| Wi-Fi adapter | `192.168.1.9/24`, InterfaceIndex 8, Private |
| Ports checked | TCP 902 and TCP 912 |
| Scope | My local VMware lab |

All tests in this phase were limited to the local lab.

## 3. Steps I followed

1. Used Nmap to check whether the Windows VMnet8 address was reachable.
2. Scanned TCP ports on the target.
3. Checked the listening ports and process ID on Windows.
4. Checked the executable signature.
5. Looked for enabled inbound VMware firewall rules.
6. Checked the active firewall profiles and the VMnet8 network profile.
7. Reviewed firewall logging, event channels, and connection-audit settings.
8. Compared the Nmap results with the TCP packets in Wireshark.

## 4. Findings

### Finding 1: Ports 902 and 912 were open from Kali

I first ran Nmap host discovery against `192.168.215.1`. Nmap reported that the host was up.

I then ran:

```bash
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
```

Nmap reported:

- `902/tcp` — open — VMware Authentication Daemon
- `912/tcp` — open — VMware Authentication Daemon

The scan showed 998 other TCP ports as filtered. I repeated the scan for ports 902 and 912, and both were still open. The saved output is in `evidence/phase1-vmware-authd-rescan.txt`.

### Finding 2: Windows showed vmware-authd listening on both ports

I used PowerShell to check the listeners. Both ports were listening on `0.0.0.0` and belonged to PID 4580. The process lookup identified PID 4580 as `vmware-authd`.

The executable signature check returned **Valid**, with **Broadcom Inc.** as the signer.

The listener results match the VMware Authd service fingerprints found by Nmap. A listener on `0.0.0.0` is bound to all local IPv4 interfaces, but that does not mean every network can reach it.

### Finding 3: Two VMware inbound Allow rules were enabled

I found these enabled rules:

- VMware Authd Service — Allow — Domain
- VMware Authd Service (private) — Allow — Private

The Domain rule had RemoteAddress set to Any. The Private rule had RemoteAddress set to LocalSubnet. Both rules showed Protocol, LocalPort, and RemotePort as Any.

These rules are linked to the VMware Authd executable. Their port filters are not limited to 902 and 912.

### Finding 4: All three firewall profiles were enabled

The ActiveStore results showed:

| Profile | Enabled | Inbound default | Outbound default |
|---|---|---|---|
| Domain | Yes | Block | Allow |
| Private | Yes | Block | Allow |
| Public | Yes | Block | Allow |

A default inbound Block setting can still allow traffic when a matching Allow rule is active.

### Finding 5: I could not confirm the VMnet8 profile

Windows showed VMnet8 as Up, but the network profile query did not return a profile for InterfaceIndex 11.

The Wi-Fi adapter was marked Private, but that does not tell me the profile assigned to VMnet8. Because of this, I could not say whether the Domain or Private VMware Authd rule applied when Kali reached the ports.

### Finding 6: Firewall logs did not show the scan

Allowed and blocked connection logging were disabled for all three firewall profiles. The configured log file was not present when I checked.

The Filtering Platform Connection audit policy showed `No Auditing`. My query for Security events 5156 and 5157 returned no matching events.

I also reviewed the available Firewall and FirewallDiagnostics events. I did not find a record that directly showed Windows allowing or blocking the Kali probes.

Since the relevant logging and auditing were disabled, the missing events cannot be used to say that no connections happened.

### Finding 7: Wireshark showed replies from both ports

The supplied PCAPNG contained 16 packets, including six TCP packets for ports 902 and 912. Wireshark reported zero dropped packets.

For each port, the packet order was:

1. Kali sent a SYN packet.
2. Windows replied with SYN-ACK.
3. Kali sent RST.

This is consistent with an Nmap TCP SYN scan. The scanner did not complete the full TCP handshake. The packet sequence supports the Nmap result that both ports were open.

## 5. My assessment

The VMware Authd service was reachable from my Kali VM over the VMware virtual network during this test. Windows showed that `vmware-authd` owned both listening ports, and Wireshark confirmed the TCP responses.

The firewall rules and the fact that the process listens on all local IPv4 interfaces are worth reviewing. However, I could not confirm which firewall rule applied to VMnet8.

I have no evidence from this test that the service was reachable from the physical LAN or the public internet. I also did not establish a successful login, vulnerability, or compromise.

## 6. Recommendations

1. Check whether VMware Authd is needed for the way VMware Workstation is being used.
2. If it is not needed, review VMware's supported options for disabling or restricting the service. Check the impact before making a change.
3. Review the Authd firewall rules and limit access to the required profiles, interfaces, ports, and remote addresses where possible.
4. Confirm the VMnet8 network profile before deciding which profile-specific firewall rule applies.
5. If approved, enable suitable firewall logging or connection auditing for a short test window. Keep a record of the settings and restore the approved configuration afterwards.
6. After an approved change, run the same scan again and compare the results.

I did not make any firewall, logging, audit, or network-profile changes during this phase.

## 7. Limits of this test

- I tested from one Kali VM on the VMware NAT virtual network.
- I did not scan from a separate physical LAN device.
- I did not test the ports from the public internet.
- I did not attempt authentication or exploitation.
- I did not identify the exact firewall rule that allowed the traffic.
- Windows did not return a NetworkCategory for VMnet8 in the queries I ran.
- The PCAPNG was inspected locally but is not included in this repository.

These limits are important. The results should not be used to claim internet exposure or a security breach.

## 8. Files and evidence

- `evidence/phase1-vmware-authd-rescan.txt` — saved Nmap rescan output
- `analysis/discovery-and-enumeration.md` — host discovery and port scan
- `analysis/windows-listener-validation.md` — Windows listener and process checks
- `analysis/firewall-rule-analysis.md` — firewall rules and active profiles
- `analysis/firewall-logging-and-audit.md` — logging and audit review
- `analysis/vmnet8-profile-analysis.md` — VMnet8 profile check
- `analysis/tcp-packet-analysis.md` — Wireshark packet analysis

## 9. Conclusion

I completed the first phase of this investigation in my VMware lab. The main result is that ports 902 and 912 were reachable from Kali and were owned by the VMware Authd process on Windows.

The packet capture supports the Nmap results. The exact firewall rule that applied to VMnet8 is still unknown, and I have not tested access beyond the VMware virtual network.
