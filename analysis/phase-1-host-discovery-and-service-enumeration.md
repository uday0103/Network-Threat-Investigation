# Phase 1: Host Discovery and Service Enumeration

## Scope

- Target: `192.168.215.1`
- Context: User-controlled Windows host's VMware VMnet8 virtual adapter
- Scanner: Kali Linux
- Scanner IP: `192.168.215.128`
- Network: VMware NAT virtual network, `192.168.215.0/24`
- Authorization: Controlled local lab
- Date: 2026-12-22

## 1. Host discovery

Command:

```bash
sudo nmap -sn 192.168.215.1
```

Observed results:

- Host reported up.
- Latency: approximately 0.0002 seconds.
- MAC address: `00:50:56:C0:00:08`
- MAC vendor identified by Nmap: VMware.

ICMP ping from Kali received no replies, while Nmap's local-network host discovery identified the host. This is consistent with ICMP echo being ignored or filtered while local ARP-based discovery succeeds.

## 2. TCP service enumeration

Command executed:

```bash
sudo nmap -sS -sV -T3 -p 1-1000 192.168.215.1
```

Observed output:

| Port | State | Service | Version fingerprint |
|---|---|---|---|
| 902/tcp | open | ssl/vmware-auth | VMware Authentication Daemon 1.10 (Uses VNC, SOAP) |
| 912/tcp | open | vmware-auth | VMware Authentication Daemon 1.0 (Uses VNC, SOAP) |

Nmap reported 998 filtered TCP ports (no-response).

## 3. Packet capture observations

Wireshark capture was taken on the Windows VMware Network Adapter VMnet8 interface with display filter:

```text
ip.addr == 192.168.215.1 && tcp
```

Observed traffic included TCP SYN probes from `192.168.215.128` to `192.168.215.1` across multiple destination ports. For destination port 912, the capture showed a SYN, a SYN-ACK response, and a subsequent RST from the Kali scanner. This is consistent with Nmap's TCP SYN scan behavior: the scanner resets the half-open connection after receiving a SYN-ACK.

## 4. Initial assessment

The VMware MAC vendor and the service fingerprints on TCP ports 902 and 912 are consistent with VMware-related services on the host's virtual networking adapter.

The two open ports are observations, not proof of a vulnerability or compromise. The 998 filtered ports did not respond to the probes; filtered does not mean closed.

## 5. Next validation steps

- Confirm on Windows which processes are listening on TCP 902 and 912.
- Determine whether the listeners are bound to the VMnet8 interface, loopback, or other interfaces.
- Review whether these VMware services are expected for the installed VMware configuration.
- Avoid exposing the services beyond the intended host/virtual network.
- Preserve a sanitized Nmap output file and Wireshark capture screenshot as evidence.

## Evidence handling

The command output and screenshot were supplied from the user's local lab. No raw packet capture is included in this repository entry. Before publishing raw captures, inspect them for personal data, credentials, tokens, and unrelated traffic.
