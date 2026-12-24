# Checking the Windows Listeners

After Nmap found ports 902 and 912 open, I checked Windows to find which process was listening on them.

## 1. Check the listening ports

I ran this command in PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 902,912 -State Listen |
Format-Table LocalAddress,LocalPort,OwningProcess
```

The output showed:

| Local address | Port | PID | Process |
|---|---:|---:|---|
| 0.0.0.0 | 902 | 4580 | vmware-authd |
| 0.0.0.0 | 912 | 4580 | vmware-authd |

Both ports were owned by PID 4580. I checked that PID with:

```powershell
Get-Process -Id 4580
```

Windows identified the process as `vmware-authd`.

The address `0.0.0.0` means the process is listening on all local IPv4 interfaces. It does not automatically mean every network can reach it. Routing and firewall rules still matter.

## 2. Check the executable signature

I checked the Authenticode signature:

```powershell
Get-AuthenticodeSignature "C:\Program Files (x86)\VMware\VMware Workstation\vmware-authd.exe" |
Format-List Status,SignerCertificate
```

The signature status was **Valid**. The signer was **Broadcom Inc.** The certificate issuer shown by PowerShell was DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1. The certificate dates shown were 28 March 2024 to 31 March 2027.

A valid signature helps confirm the publisher and file integrity at the time I checked it. It does not prove that a service is safe to expose in every situation.

## Result

The Windows process check matched the VMware Authentication Daemon fingerprints reported by Nmap for ports 902 and 912.

I did not find evidence of a vulnerability or compromise in this step. I also did not stop the service or change its firewall rules, because that could affect VMware Workstation.
