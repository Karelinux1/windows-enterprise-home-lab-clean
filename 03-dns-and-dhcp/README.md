# Project 03 — DNS and DHCP

> Identifying hostnames, domain names and network addresses are anonymized. Examples use documentation-only addresses; screenshots are redacted.

[Portfolio Home](../README.md) · [Previous: Active Directory](../02-active-directory/README.md)

## Overview

This project demonstrates Windows DNS administration, client name-resolution troubleshooting and preparation for DHCP deployment in a Windows Server 2022 Active Directory lab.

**Status:** DNS exercises completed; DHCP role installed but scope configuration and lease testing deferred.

## Lab environment

| Component | Configuration |
|---|---|
| Domain controller | DC01 |
| Domain | lab.example.test |
| Static IPv4 (anonymized) | 192.0.2.10/24 |
| DNS | Active Directory-integrated Windows DNS |
| Client | Domain-joined Windows workstation |

## 1. DNS forwarders

Configured and inspected DNS forwarders for external name resolution.

![DNS forwarders](screenshots/01-dns-forwarders-configuration.png)

## 2. Reverse lookup zone

Created a reverse lookup zone to support IP-to-hostname resolution.

![Reverse lookup zone](screenshots/02-reverse-lookup-zone.png)

## 3. PTR verification

Verified reverse DNS lookup using a PTR record.

![PTR verification](screenshots/03-ptr-record-verification.png)

## 4. A and CNAME records

Created and tested host (A) and alias (CNAME) records.

![A and CNAME records](screenshots/04-a-and-cname-records.png)

## 5. Client DNS troubleshooting

Tested internal and external DNS resolution and flushed the client resolver cache. The following commands illustrate the exercise using anonymized names.

```powershell
nslookup intranet.lab.example.test
nslookup helpdesk.lab.example.test
nslookup microsoft.com
ipconfig /displaydns
ipconfig /flushdns
nslookup helpdesk.lab.example.test
```

![Client DNS troubleshooting](screenshots/05-client-dns-troubleshooting.png)

## 6. DHCP role installation

Installed the DHCP Server role and management tools. Installation succeeded without requiring a restart. The service was stopped and disabled to avoid competing with the existing network DHCP server.

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Stop-Service DHCPServer
Set-Service DHCPServer -StartupType Disabled
Get-WindowsFeature DHCP
Get-Service DHCPServer
```

![DHCP installation](screenshots/06-dhcp-server-installation.png)

## 7. Static IP verification

The installation reported a static IP warning. Subsequent inspection verified that the Wi-Fi interface had a manually configured IPv4 address with a /24 prefix and DHCP client configuration disabled. The cause of the installation warning was not established.

```powershell
Get-NetIPAddress -InterfaceAlias "Wi-Fi" -AddressFamily IPv4
Get-NetIPInterface -InterfaceAlias "Wi-Fi" -AddressFamily IPv4
```

![Static IP verification](screenshots/07-static-ip-verification.png)

## Verification and next steps

- [x] DNS forwarders
- [x] Reverse lookup zone and PTR verification
- [x] A and CNAME records
- [x] Client DNS troubleshooting
- [x] DHCP role installation and static IP verification
- [ ] Isolated DHCP test network
- [ ] DHCP authorization, scopes, reservations and lease testing

DHCP remains disabled until an isolated test network is available. No DHCP scope or lease validation is claimed.

## Skills demonstrated

Windows DNS administration, forward and reverse resolution, DNS cache troubleshooting, PowerShell verification, Windows Server role installation and safe network change management.

[Return to Main Portfolio](../README.md)
