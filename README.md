# Network Threat Investigation

A hands-on network security investigation portfolio project using **Nmap** and **Wireshark**.

> **Status:** Phase 1 completed for the scoped VMware NAT lab. The findings and limitations are documented in the final report.

## Objectives

- Discover hosts and exposed services in an authorized lab network.
- Analyze packet captures for DNS, TCP, and HTTP activity.
- Identify and document suspicious or unexpected network behavior.
- Correlate scan observations with packet-level evidence.
- Produce a concise investigation report with limitations and remediation recommendations.

## Tools

- Nmap — host discovery and service enumeration
- Wireshark — packet capture and protocol analysis
- Windows and Kali Linux — lab endpoints (final topology to be documented)

## Lab safety and scope

All testing must be limited to systems and networks that I own or have explicit permission to assess. No public targets or third-party networks are in scope.

Any published packet captures, screenshots, and logs will be reviewed and sanitized to remove personal data, public IPs where inappropriate, credentials, tokens, and other sensitive information.

## Investigation workflow

1. **Define scope:** document the lab devices, IP range, authorization, and test window.
2. **Discover:** perform a controlled Nmap host-discovery scan.
3. **Enumerate:** identify services on the authorized lab target and record the exact command and output.
4. **Capture:** capture relevant traffic in Wireshark during the controlled tests.
5. **Analyze:** inspect DNS queries, TCP handshakes, connection behavior, and any unexpected traffic.
6. **Correlate:** compare Nmap observations with packet-capture evidence.
7. **Report:** document observations, evidence references, impact, confidence, and recommended actions.

## Repository structure

```text
Network-Threat-Investigation/
├── README.md
├── analysis/
│   ├── investigation-notes.md
│   └── phase-1-*.md
├── evidence/
│   ├── README.md
│   └── phase1-vmware-authd-rescan.txt
├── reports/
│   ├── README.md
│   └── phase-1-final-investigation-report.md
└── screenshots/
    └── README.md
```

## Phase 1 findings

- TCP ports 902 and 912 on the Windows VMnet8 address responded to controlled Nmap SYN probes from the Kali VM.
- Windows-side listener checks attributed both ports to `vmware-authd.exe`.
- Enabled VMware Authd inbound Allow rules were identified for Domain and Private profiles.
- The effective Windows Firewall baseline showed all profiles enabled, with inbound Block and outbound Allow.
- The VMnet8 NetworkCategory was not returned by the collected query, so the exact applicable VMware firewall rule remains unconfirmed.
- Packet-level Wireshark evidence corroborated the SYN, SYN-ACK, RST sequence for both ports.

**Scope limitation:** These observations establish reachability from the Kali VM over the VMware virtual network only. They do not establish physical LAN or public internet exposure, successful authentication, or exploitation.

See the [Phase 1 final investigation report](reports/phase-1-final-investigation-report.md) for methodology, detailed findings, evidence references, limitations, and recommendations.

## Reproducibility

For each test, the documentation will include:
- Date and lab environment
- Target scope (sanitized)
- Exact command or Wireshark display filter
- Relevant output or screenshot
- Interpretation and limitations

## Author

Uday Kumar
