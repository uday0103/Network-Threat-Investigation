# VMware Authd TCP SYN Scan — Packet Analysis

## Objective and endpoints
Analyze the supplied Kali Wireshark PCAPNG for the controlled Nmap SYN scan of the Windows VMware NAT host.
- Kali: `192.168.215.128`
- Windows VMnet8: `192.168.215.1`
- Tested ports: TCP 902 and 912
- Capture interface: Kali `eth0`
- Supplied capture: `phase1-vmware-authd-tcp-scan.pcapng`

## Capture summary
The PCAPNG contained 16 packets, including six TCP packets for the tested ports. The capture reported zero dropped packets. The first TCP probe timestamp was 2026-12-22 15:32:02 UTC. The source port shown was 39934.

| Order | Source | Destination | Flags | Interpretation |
|---:|---|---|---|---|
| 1 | 192.168.215.128:39934 | 192.168.215.1:902 | SYN | Kali initiates probe |
| 2 | 192.168.215.1:902 | 192.168.215.128:39934 | SYN, ACK | Target responds |
| 3 | 192.168.215.128:39934 | 192.168.215.1:902 | RST | Scanner resets half-open connection |
| 4 | 192.168.215.128:39934 | 192.168.215.1:912 | SYN | Kali initiates probe |
| 5 | 192.168.215.1:912 | 192.168.215.128:39934 | SYN, ACK | Target responds |
| 6 | 192.168.215.128:39934 | 192.168.215.1:912 | RST | Scanner resets half-open connection |

This sequence is consistent with an Nmap TCP SYN scan (`-sS`): SYN, SYN-ACK response, then RST rather than completing the TCP three-way handshake.

## Assessment and limitations
Both ports responded to the Kali VM over the VMware virtual network. The capture corroborates the Nmap open-port observations. It does not demonstrate successful authentication, exploitation, application-level authorization, physical LAN exposure, or public internet exposure. It does not identify which Windows Firewall rule permitted the packets.

## Reproduction
```bash
sudo nmap -sS -p 902,912 192.168.215.1
```
Wireshark display filter:
```text
ip.addr == 192.168.215.1 && tcp.port in {902 912}
```

The PCAPNG itself was inspected locally but is not stored in this repository; this document records the verified packet observations.
