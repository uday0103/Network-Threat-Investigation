# Network Threat Investigation

This is a network investigation I carried out in my VMware lab. I used Kali Linux, Nmap, Wireshark, and Windows PowerShell to check two open ports on my Windows host.

**Status:** Phase 1 is complete for the VMware NAT lab described here.

## What I wanted to check

- Find the Windows host on my lab network.
- Check which TCP ports were open.
- Find the Windows process listening on those ports.
- Review the related firewall rules and logging settings.
- Compare the Nmap results with the packets in Wireshark.

## Tools used

- Kali Linux and Nmap for host discovery and port scanning.
- Wireshark for checking TCP packets.
- Windows PowerShell for checking listeners, processes, firewall rules, and logs.
- Windows and VMware Workstation for the lab.

## Main results

- Kali (`192.168.215.128`) could reach the Windows VMnet8 address (`192.168.215.1`) over the VMware virtual network.
- Nmap found TCP ports **902** and **912** open.
- Windows checks showed that both ports belonged to the `vmware-authd` process (PID 4580).
- I found enabled inbound VMware Authd Allow rules for the Domain and Private profiles.
- All three Windows Firewall profiles were enabled. Their default inbound action was Block and outbound action was Allow.
- Windows did not return a NetworkCategory for VMnet8, so I could not confirm which profile-specific rule applied.
- Wireshark showed a SYN, SYN-ACK, and RST sequence for both ports. This matched the Nmap SYN scan result.

These results show reachability from my Kali VM inside the VMware virtual network. They do **not** prove that the ports are reachable from a physical LAN or the internet. I did not test authentication or attempt exploitation.

## Project files

- `analysis/` contains the steps and results from each part of the investigation.
- `evidence/` contains the saved Nmap rescan output.
- `reports/` contains the full Phase 1 report.
- `screenshots/` is reserved for screenshots from the actual lab.

## Evidence note

I inspected the Wireshark PCAPNG file locally and recorded the packet details in `analysis/tcp-packet-analysis.md`. The PCAPNG file itself is not included in this repository. The saved Nmap rescan output is in `evidence/phase1-vmware-authd-rescan.txt`.

## Final report

Read the [Phase 1 investigation report](reports/phase-1-final-investigation-report.md).

## Author

Uday Kumar
