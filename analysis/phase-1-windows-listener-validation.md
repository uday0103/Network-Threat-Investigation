# Phase 1: Windows Listener Validation

## Objective

Validate the Windows process listening on the TCP ports identified by the Nmap scan.

## PowerShell commands

```powershell
Get-NetTCPConnection -LocalPort 902,912 -State Listen |
Format-Table LocalAddress,LocalPort,OwningProcess

Get-Process -Id 4580
```

## Observed results

| Local address | TCP port | PID | Process |
|---|---:|---:|---|
| 0.0.0.0 | 902 | 4580 | vmware-authd |
| 0.0.0.0 | 912 | 4580 | vmware-authd |

The process query identified PID 4580 as `vmware-authd`.

## Interpretation

The Windows listener information is consistent with the Nmap service fingerprints identifying VMware Authentication Daemon on TCP ports 902 and 912. This supports the assessment that the observed listeners are VMware-related services in this lab.

Both listeners are bound to `0.0.0.0`, which means they listen on all local IPv4 interfaces, not only the VMnet8 address. This is an exposure consideration, but does not by itself prove that the services are reachable from every network or that they are vulnerable. Reachability depends on host firewall rules and network controls.

## Recommended validation

- Confirm the Windows service configuration and executable path for `vmware-authd`.
- Verify the executable's digital signature and that it belongs to the installed VMware product.
- Review Windows Defender Firewall inbound rules for TCP 902 and 912 and their applicable profiles/scopes.
- Confirm whether listening on all IPv4 interfaces is expected for this VMware installation.
- Do not stop the service or change firewall rules during evidence collection unless the impact is understood and the change is authorized.

## Conclusion

The Nmap observations were correlated with Windows process-level evidence. The current evidence indicates expected VMware authentication daemon listeners on TCP ports 902 and 912. No vulnerability or compromise has been established by these observations.
