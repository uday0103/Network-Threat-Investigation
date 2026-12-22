# Windows Listener and Executable Validation

## Listener and process attribution
Commands:
```powershell
Get-NetTCPConnection -LocalPort 902,912 -State Listen |
Format-Table LocalAddress,LocalPort,OwningProcess

Get-Process -Id 4580
```

Observed:

| Local address | TCP port | PID | Process |
|---|---:|---:|---|
| 0.0.0.0 | 902 | 4580 | vmware-authd |
| 0.0.0.0 | 912 | 4580 | vmware-authd |

Both listeners were bound to `0.0.0.0`, meaning all local IPv4 interfaces. This is an exposure consideration, not proof of reachability from every network. Reachability depends on firewall policy and network controls.

## Executable signature
Command:
```powershell
Get-AuthenticodeSignature "C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe" |
Format-List Status,SignerCertificate
```
Observed signature status: Valid. Signer: Broadcom Inc. Issuer: DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1. Certificate validity reported by PowerShell: 28 March 2024 through 31 March 2027.

A valid Authenticode signature supports the executable's publisher/integrity assessment at validation time; it does not prove the process is safe in every context or that its exposure is appropriate.

## Assessment
Windows listener ownership correlates with Nmap's VMware Authentication Daemon fingerprints on TCP 902 and 912. No vulnerability or compromise was established. Do not stop the service or alter firewall rules without assessing VMware Workstation dependencies and obtaining authorization.
