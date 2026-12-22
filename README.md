# Network Threat Investigation

A hands-on network security investigation portfolio project using **Nmap** and **Wireshark**.

> **Status:** Lab setup and evidence collection in progress. Findings will be added only after the tests are performed and verified.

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
│   └── investigation-notes.md
├── evidence/
│   └── README.md
├── reports/
│   └── README.md
└── screenshots/
    └── README.md
```

## Findings

No findings are claimed yet. Results, screenshots, and packet-capture references will be added after the lab investigation is completed.

## Reproducibility

For each test, the documentation will include:
- Date and lab environment
- Target scope (sanitized)
- Exact command or Wireshark display filter
- Relevant output or screenshot
- Interpretation and limitations

## Author

Uday Kumar
