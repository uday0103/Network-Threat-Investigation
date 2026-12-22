# Host Discovery and Service Enumeration

## Scope
- Date: 22 December 2026
- Scanner: Kali Linux VM, `192.168.215.128`
- Target: Windows host VMware VMnet8 address, `192.168.215.1`
- Virtual network: `192.168.215.0/24` (VMware NAT)
- Authorization: controlled local lab

## Host discovery
Command:
```bash
sudo nmap -sn 192.168.215.1
```
Observed: host up, latency approximately 0.0002 seconds; MAC `00:50:56:C0:00:08`, identified by Nmap as VMware. Kali's ICMP ping received no replies, while Nmap local-network discovery identified the host. This is consistent with ICMP echo being ignored or filtered while ARP-based discovery succeeds.

## Service enumeration
Command:
```bash
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
```

| Port | State | Service fingerprint |
|---|---|---|
| 902/tcp | Open | ssl/vmware-auth — VMware Authentication Daemon 1.10 (Uses VNC, SOAP) |
| 912/tcp | Open | vmware-auth — VMware Authentication Daemon 1.0 (Uses VNC, SOAP) |

Nmap reported 998 filtered TCP ports (no response). Filtered does not mean closed.

## Timestamped rescan
Command:
```bash
date -u
sudo nmap -sS -sV -T3 -p 902,912 -oN phase1-vmware-authd-rescan.txt 192.168.215.1
```
The supplied terminal output recorded `date -u` as Tue Dec 22 03:27:57 PM UTC 2026. Nmap reported start at 2026-12-22 10:28 -0500 (15:28 UTC), completed in 1.73 seconds, host up with approximately 0.00044-second latency, and both TCP 902 and 912 open with the same VMware Authd fingerprints. The raw displayed output is preserved in `evidence/phase1-vmware-authd-rescan.txt`.

## Assessment
The VMware MAC vendor and service fingerprints are consistent with VMware-related services. Repeated scans confirm reachability from this Kali VM to the Windows VMnet8 address at the time of testing. These observations do not establish vulnerability, compromise, authentication success, or exposure from the physical LAN/public internet.

## Reproduction
```bash
sudo nmap -sn 192.168.215.1
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
sudo nmap -sS -sV -T3 -p 902,912 192.168.215.1
```
