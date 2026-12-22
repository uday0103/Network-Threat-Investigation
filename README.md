# Network Threat Investigation

A hands-on network security investigation portfolio project using **Nmap**, **Wireshark**, Windows PowerShell, and Kali Linux.

> **Status:** Phase 1 completed for the scoped VMware NAT lab. See the final report for findings, limitations, and recommendations.

## Objectives
- Discover hosts and services in an authorized lab network.
- Analyze packet captures and TCP behavior.
- Correlate network observations with endpoint and firewall configuration.
- Document evidence, limitations, and defensible security recommendations.

## Tools
- Nmap — host discovery and service enumeration
- Wireshark — packet capture and protocol analysis
- Windows PowerShell — listener, process, and firewall validation
- Kali Linux and Windows — authorized lab endpoints

## Lab safety and scope
All testing is limited to systems and networks owned by the author or explicitly authorized for assessment. No public targets or third-party networks are in scope. Evidence is reviewed for credentials, tokens, personal data, and unrelated traffic before publication.

## Phase 1 findings
- TCP ports 902 and 912 on Windows VMnet8 address `192.168.215.1` responded to controlled SYN probes from Kali `192.168.215.128`.
- Windows listener checks attributed both ports to `vmware-authd.exe`.
- Enabled VMware Authd inbound Allow rules were identified for Domain and Private profiles.
- ActiveStore showed all firewall profiles enabled, with inbound Block and outbound Allow defaults.
- VMnet8's NetworkCategory was not returned by the collected query; the exact applicable firewall rule remains unconfirmed.
- Wireshark corroborated SYN, SYN-ACK, RST sequences for both ports.

**Scope limitation:** The evidence establishes reachability from the Kali VM over the VMware virtual network only. It does not establish physical LAN or public internet exposure, successful authentication, or exploitation.

## Repository structure
```text
Network-Threat-Investigation/
├── README.md
├── analysis/
│   ├── discovery-and-enumeration.md
│   ├── windows-listener-validation.md
│   ├── firewall-rule-analysis.md
│   ├── firewall-logging-and-audit.md
│   ├── vmnet8-profile-analysis.md
│   └── tcp-packet-analysis.md
├── evidence/
│   ├── README.md
│   └── phase1-vmware-authd-rescan.txt
├── reports/
│   ├── README.md
│   └── phase-1-final-investigation-report.md
└── screenshots/
    └── README.md
```

## Final report
See [Phase 1 Final Investigation Report](reports/phase-1-final-investigation-report.md).

## Evidence
The raw timestamped Nmap rescan output is stored in `evidence/phase1-vmware-authd-rescan.txt`. The supplied PCAPNG was inspected locally; its verified packet observations are documented in `analysis/tcp-packet-analysis.md`, but the binary capture itself is not stored in this repository.

## Author
Uday Kumar
