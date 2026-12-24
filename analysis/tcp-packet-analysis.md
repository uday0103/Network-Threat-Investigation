# Checking the TCP Packets in Wireshark

I used the supplied Wireshark PCAPNG capture to check what happened when Kali scanned ports 902 and 912 on the Windows host.

## Lab details

- Kali: `192.168.215.128`
- Windows VMnet8: `192.168.215.1`
- Ports checked: TCP 902 and 912
- Capture interface: Kali `eth0`
- Capture file inspected locally: `phase1-vmware-authd-tcp-scan.pcapng`

## Capture summary

The capture contained 16 packets. Six of them were TCP packets for the two ports. Wireshark reported zero dropped packets. The first TCP probe was at 15:32:02 UTC on 22 December 2026. The source port shown was 39934.

## Packet sequence

| Step | Source | Destination | TCP flags | What happened |
|---:|---|---|---|---|
| 1 | 192.168.215.128:39934 | 192.168.215.1:902 | SYN | Kali sent a probe to port 902 |
| 2 | 192.168.215.1:902 | 192.168.215.128:39934 | SYN, ACK | Windows replied |
| 3 | 192.168.215.128:39934 | 192.168.215.1:902 | RST | Kali reset the connection |
| 4 | 192.168.215.128:39934 | 192.168.215.1:912 | SYN | Kali sent a probe to port 912 |
| 5 | 192.168.215.1:912 | 192.168.215.128:39934 | SYN, ACK | Windows replied |
| 6 | 192.168.215.128:39934 | 192.168.215.1:912 | RST | Kali reset the connection |

This is the normal pattern for a TCP SYN scan: the scanner sends SYN, the target replies with SYN-ACK, and the scanner sends RST instead of completing the full TCP handshake.

## What I found

Both ports replied to the Kali VM. This packet sequence supports the Nmap result that ports 902 and 912 were open during the test.

The capture does not show a successful login, exploitation, or access to the VMware service. It also cannot tell me which Windows Firewall rule allowed the traffic. The test was only between the Kali VM and the Windows host over the VMware virtual network.

## Repeat the scan

```bash
sudo nmap -sS -p 902,912 192.168.215.1
```

Wireshark display filter:

```text
ip.addr == 192.168.215.1 && tcp.port in {902 912}
```

The PCAPNG was inspected locally but is not included in this repository. This file records the packet observations from that capture.
