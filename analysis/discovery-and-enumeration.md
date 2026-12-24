# Host Discovery and Port Scan

## Lab details

- Date: 22 December 2026
- Scanner: Kali Linux VM — `192.168.215.128`
- Target: Windows host VMnet8 address — `192.168.215.1`
- Network: `192.168.215.0/24`
- Network type: VMware NAT
- Scope: My local lab

## 1. Check whether the host was reachable

I first used Nmap host discovery:

```bash
sudo nmap -sn 192.168.215.1
```

Nmap reported that the host was up. The reported latency was about 0.0002 seconds. The MAC address was `00:50:56:C0:00:08`, which Nmap identified as VMware.

A normal ping from Kali did not receive a reply, but Nmap still found the host. One possible reason is that ICMP echo requests were not answered while local network discovery using ARP worked.

## 2. Scan TCP ports

I then scanned TCP ports 1–1000:

```bash
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
```

Nmap reported:

| Port | State | Service detected |
|---|---|---|
| 902/tcp | Open | VMware Authentication Daemon |
| 912/tcp | Open | VMware Authentication Daemon |

The scan showed 998 other TCP ports as filtered. A filtered result means Nmap did not receive a response that allowed it to decide whether the port was open or closed.

## 3. Repeat the scan

I ran a smaller scan to check ports 902 and 912 again:

```bash
date -u
sudo nmap -sS -sV -T3 -p 902,912 -oN phase1-vmware-authd-rescan.txt 192.168.215.1
```

The saved output shows that the host was up and both ports were still open. Nmap identified the same VMware Authd services. The scan took 1.73 seconds.

The raw output is saved in `evidence/phase1-vmware-authd-rescan.txt`.

## What I found

The scan shows that my Kali VM could reach TCP ports 902 and 912 on the Windows VMnet8 address at the time of testing. The VMware MAC address and service fingerprints are consistent with VMware services.

This scan does not show that the service is vulnerable, that anyone logged in, or that the ports are reachable from outside the VMware virtual network.

## Commands to repeat the checks

```bash
sudo nmap -sn 192.168.215.1
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
sudo nmap -sS -sV -T3 -p 902,912 192.168.215.1
```
