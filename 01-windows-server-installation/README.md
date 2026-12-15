# Project 01 — Windows Server 2022 Installation

> Hostnames, domain names and private network addresses in this document are anonymized for publication. Verification outcomes are unchanged.

[Portfolio Home](../README.md) · [Next: Active Directory](../02-active-directory/README.md)

## 1. Overview

Installed and configured Windows Server 2022 with Desktop Experience on physical hardware to establish the foundation for a Windows enterprise-style home lab.

**Project status:** Completed.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Hardware | MacBook Air Early 2014 (Intel) |
| Memory | 8 GB RAM |
| Storage | Internal SSD |
| Operating system | Windows Server 2022 Standard Evaluation |
| Installation type | Desktop Experience |
| Installation method | Boot Camp |
| Administration | Server Manager and Windows PowerShell |

## 3. Project Objectives

- Install Windows Server and prepare it for server roles.
- Configure the hostname and network settings.
- Verify connectivity, DNS resolution and update status.
- Document the configuration and troubleshooting process.

## 4. Installation and Initial Configuration

Windows Server was installed on the physical MacBook Air using Boot Camp. The server was renamed to `DC01`, and its Wi-Fi connection was configured and tested. Server Manager was opened and verified.

The following commands are useful for inspecting and verifying the installation:

```powershell
hostname
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
ipconfig /all
Get-NetAdapter
Get-NetIPConfiguration
```

## 5. Network Configuration

| Setting | Initial configuration |
|---|---|
| Hostname | DC01 |
| IPv4 | 192.0.2.10 (manually configured static address) |
| Subnet mask | 255.255.255.0 (/24) |
| Default gateway | 192.0.2.1 |
| Initial IPv4 DNS | 192.0.2.1 |
| Network connection | Wi-Fi |

The initial DNS setting applied before AD DS deployment; it is not a statement of the current Domain Controller DNS configuration. The router DHCP reservation was not confirmed, so an address conflict remains a potential risk.

## 6. Connectivity Testing

During network preparation, the following results were recorded:

| Test | Observed result |
|---|---|
| `ping 192.0.2.1` | Successful gateway replies |
| `ping 1.1.1.1` and `ping 8.8.8.8` | Timed out during initial testing |
| `Test-NetConnection 1.1.1.1 -Port 443` | TCP connection successful |
| `Test-NetConnection microsoft.com -Port 443` | TCP connection successful |
| `nslookup microsoft.com. 1.1.1.1` | DNS resolution successful |

An ICMP timeout alone did not establish an internet outage. TCP and DNS tests confirmed connectivity. After the static IPv4 configuration, connectivity was checked again and reported working.

## 7. Windows Updates

Windows Update was checked and reported up to date during the initial server setup.

## 8. Security Considerations

- Protect administrator credentials and keep Windows Firewall enabled.
- Apply security updates and use least privilege.
- Avoid exposing server services directly to the internet.
- Exclude passwords and other secrets from public documentation.

## 9. Verification Checklist

- [x] Windows Server installed and accessible.
- [x] Hostname configured as DC01.
- [x] Network adapter detected and connected.
- [x] Static IPv4, subnet mask and gateway configured.
- [x] Network connectivity verified.
- [x] DNS resolution tested during preparation.
- [x] Windows Update status checked.
- [x] Server Manager verified.

## 10. Screenshots and Evidence

### Server Manager Dashboard

![Server Manager Dashboard](screenshots/02-server-manager-dashboard.png)

## 11. Troubleshooting

Initial external ping tests timed out despite successful local gateway connectivity. TCP port 443 and explicit DNS queries were used to distinguish ICMP behavior from an actual loss of internet access. The exact reason for the ICMP timeouts was not established.

## 12. Skills Demonstrated

- Windows Server installation and administration
- Physical server setup
- IPv4 addressing and network adapter configuration
- PowerShell diagnostics and network troubleshooting
- Update verification and technical documentation

## 13. Next Project

[Project 02 — Active Directory Domain Services](../02-active-directory/README.md)

[Return to Main Portfolio](../README.md)
