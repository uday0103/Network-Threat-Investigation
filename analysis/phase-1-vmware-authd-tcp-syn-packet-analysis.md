# Phase 1: VMware Authentication Daemon TCP SYN Scan — Packet Analysis

## Objective

Validate the TCP responses from the Windows VMware NAT host observed during the controlled Nmap SYN scan from the Kali Linux VM.

## Lab endpoints

- Scanner: Kali Linux VM, `192.168.215.128`
- Target: Windows host VMnet8 address, `192.168.215.1`
- Tested TCP ports: `902` and `912`
- Capture interface: Kali `eth0`
- Capture file supplied for analysis: `phase1-vmware-authd-tcp-scan.pcapng`

## Packet observations

The PCAPNG contains 16 captured packets, including six TCP packets for the tested ports. No packets were reported dropped in the capture.

| Sequence | Source | Destination | TCP flags | Interpretation |
|---:|---|---|---|---|
| 1 | 192.168.215.128:39934 | 192.168.215.1:902 | SYN | Kali initiates a TCP SYN probe |
| 2 | 192.168.215.1:902 | 192.168.215.128:39934 | SYN, ACK | Target responds to the probe |
| 3 | 192.168.215.128:39934 | 192.168.215.1:902 | RST | Scanner resets the half-open connection |
| 4 | 192.168.215.128:39934 | 192.168.215.1:912 | SYN | Kali initiates a TCP SYN probe |
| 5 | 192.168.215.1:912 | 192.168.215.128:39934 | SYN, ACK | Target responds to the probe |
| 6 | 192.168.215.128:39934 | 192.168.215.1:912 | RST | Scanner resets the half-open connection |

Capture timestamp for the first TCP probe: 2026-12-22 15:32:02 UTC. The six TCP packets occur within approximately 0.7 milliseconds.

## Analysis

Both TCP ports returned SYN-ACK responses to the Kali VM. The scanner then sent RST packets rather than completing the TCP three-way handshake. This is consistent with TCP SYN scanning using Nmap `-sS`.

The packet evidence independently corroborates the earlier Nmap result that TCP ports 902 and 912 were open/reachable from the Kali VM over the VMware virtual network. Earlier Windows-side validation attributed listeners on both ports to the `vmware-authd.exe` process (PID 4580).

## Security significance

The service was reachable from the Kali VM on the lab's VMware virtual network. This is a verified internal lab observation that warrants review of service necessity and firewall scope.

## Limitations

- The capture does not demonstrate successful authentication or exploitation.
- It does not establish exposure from the physical LAN or the public internet.
- SYN-ACK responses show TCP-level responsiveness, not application-level authorization.
- The capture alone does not identify which Windows Firewall rule permitted the traffic.
- The six TCP packets are consistent with a SYN scan; they do not represent completed TCP sessions.

## Evidence and reproducibility

The original PCAPNG was provided by the lab operator and inspected locally. The packet sequence, endpoint addresses, ports, flags, and capture timestamp above were decoded from that file. The PCAPNG itself is not stored in this repository by this text-only GitHub commit.

Reproduction command on Kali:

```bash
sudo nmap -sS -p 902,912 192.168.215.1
```

Suggested Wireshark display filter:

```text
ip.addr == 192.168.215.1 && tcp.port in {902 912}
```
