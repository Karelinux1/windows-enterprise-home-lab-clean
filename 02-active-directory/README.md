# Project 02 — Active Directory Domain Services

> Hostnames, domain names and private network addresses in this document are anonymized for publication. Verification outcomes are unchanged.

[Portfolio Home](../README.md) · [Previous: Windows Server Installation](../01-windows-server-installation/README.md)

## 1. Overview

This project demonstrates the deployment and configuration of Active Directory Domain Services (AD DS) in a Windows Server 2022 home lab.

The objective was to establish a centralized domain environment for managing users, computers, security groups, authentication, and network resources.

**Project Status:** Completed — both clients verified.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Server Operating System | Windows Server 2022 Standard Evaluation |
| Server Hostname | DC01 |
| Server Hardware | MacBook Air Early 2014 |
| Server RAM | 8 GB |
| Domain Name | lab.example.test |
| NetBIOS Domain Name | LAB |
| Server IP Address | 192.0.2.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.0.2.1 |
| Network Connection | Wi-Fi |
| Directory Services | Active Directory Domain Services |
| DNS Server | Windows DNS Server |

## 3. Project Objectives

- Install Active Directory Domain Services.
- Promote Windows Server to a Domain Controller.
- Create a new Active Directory forest and domain.
- Configure DNS for domain services.
- Create Organizational Units (OUs).
- Create and manage domain user accounts.
- Create security groups and manage memberships.
- Join Windows client computers to the domain.
- Establish centralized authentication.

## 4. Network Configuration

Before deploying Active Directory, a static IPv4 address was manually configured on the server.

| Network Setting | Value |
|---|---|
| IPv4 Address | 192.0.2.10 |
| Subnet Prefix | /24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.0.2.1 |

Network connectivity was verified before proceeding with the Active Directory deployment.

The static IP address provides a consistent address for domain services, although a DHCP reservation has not been configured on the router.

## 5. Active Directory Installation

The Active Directory Domain Services role was installed using the Add Roles and Features Wizard in Server Manager.

![AD DS Installation Complete](screenshots/03-adds-installation-complete.png)

After installation, the server was promoted to a Domain Controller.

## 6. Domain Controller Promotion

A new Active Directory forest was created using the domain name:

`lab.example.test`

The server was configured to provide centralized directory and authentication services.

### Deployment Configuration

![Domain Controller Promotion](screenshots/04-domain-controller-promotion.png)

### Prerequisites Check

The configuration wizard performed prerequisite checks before the Domain Controller promotion.

![Domain Controller Prerequisites](screenshots/05-domain-controller-prerequisites.png)

### Domain Controller Dashboard

Following the promotion and server restart, the installed server roles were available through Server Manager.

![Domain Controller Dashboard](screenshots/06-domain-controller-dashboard.png)

## 7. Active Directory Domain

Active Directory Users and Computers (ADUC) was used to access and manage the newly created domain.

![Active Directory Domain](screenshots/07-active-directory-domain.png)

## 8. Organizational Units

Organizational Units were created to organize domain objects and establish a structured administrative environment.

This configuration provides a foundation for delegated administration and future Group Policy implementation.

![Organizational Units](screenshots/08-organizational-units.png)

## 9. Domain User Management

Domain user accounts were created using Active Directory Users and Computers.

This exercise demonstrates centralized identity management and preparation for domain-based authentication.

![Domain Users](screenshots/09-domain-users.png)

## 10. Security Group Management

Security groups were created to organize domain users and support group-based access management.

Using security groups simplifies permission management and provides a foundation for role-based access control.

![Security Groups](screenshots/10-security-groups.png)

## 11. DNS Configuration

Windows DNS Server was configured to support Active Directory domain services.

DNS enables client computers to locate the Domain Controller and resolve domain-related hostnames and service records.

![DNS Configuration](screenshots/11-dns-configuration.png)

## 12. Windows Client Domain Integration

Windows client computers were joined to the `lab.example.test` domain.

This demonstrates the integration of client devices into a centrally managed Windows environment.

### Client 01

![Client 01 Domain Joined](screenshots/12-client01-domain-joined.png)

### Client 02

![Client 02 Domain Joined](screenshots/13-client02-domain-joined.png)

## 13. Administrative Tools

The following administrative tools were used during this project:

- Windows Server Manager
- Active Directory Users and Computers
- DNS Manager
- Windows Network Adapter Properties
- Windows System Properties
- PowerShell

## 14. Verification Commands

The following PowerShell commands can be used to verify the Active Directory environment.

### Verify AD DS Installation

```powershell
Get-WindowsFeature AD-Domain-Services
```

### Verify the Active Directory Domain

```powershell
Get-ADDomain
```

### Verify the Active Directory Forest

```powershell
Get-ADForest
```

### Identify the Domain Controller

```powershell
Get-ADDomainController
```

### List Organizational Units

```powershell
Get-ADOrganizationalUnit -Filter *
```

### List Domain Users

```powershell
Get-ADUser -Filter *
```

### List Domain Groups

```powershell
Get-ADGroup -Filter *
```

### List Domain Computers

```powershell
Get-ADComputer -Filter *
```

### Verify DNS Zones

```powershell
Get-DnsServerZone
```

### Verify Domain Controller Health

```powershell
dcdiag /q
```


### Verification Results

| Test | Result |
|---|---|
| Domain Controller health (dcdiag /q) | Passed — no errors reported |
| CLIENT02 IPv4 DNS configuration | Passed — 192.0.2.10 |
| CLIENT02 Domain Controller discovery (nltest) | Passed — DC01.lab.example.test |
| CLIENT02 domain authentication | Passed |
| CLIENT02 secure channel verification | Passed |
| CLIENT01 domain authentication and secure channel | Passed — domain authentication and secure channel verified |

### CLIENT02 Secure Channel Verification

A domain trust relationship issue was diagnosed and successfully repaired using PowerShell without removing the workstation from the domain.

![CLIENT02 Verification](screenshots/17-secure-channel-verification.png)

The original cause remains unconfirmed. The repair was performed from an elevated local administrator session using `Test-ComputerSecureChannel -Repair` with domain administrator credentials. The secure channel subsequently returned `True`. The troubleshooting process will be documented in Project 08 — Help Desk Scenarios.

### CLIENT01 Domain Authentication and Secure Channel Verification

![CLIENT01 verification evidence](screenshots/18-client01-domain-verification.png)

The corrected screenshot shows CLIENT01 with successful domain authentication and a secure channel test returning `True`.

## 15. Verification Checklist

- [x] Static IPv4 address configured
- [x] Network connectivity verified
- [x] Active Directory Domain Services installed
- [x] Server promoted to Domain Controller
- [x] Active Directory forest created
- [x] lab.example.test domain created
- [x] DNS configured
- [x] Organizational Units created
- [x] Domain users created
- [x] Security groups created
- [x] Windows clients joined to the domain
- [x] CLIENT02 domain authentication and secure channel verification (after repair)
- [x] CLIENT01 domain authentication and secure channel verification
- [x] Domain Controller health verification (`dcdiag /q` reported no errors)

## 16. Security Considerations

- Administrative credentials must be protected.
- Standard users should not receive unnecessary administrative privileges.
- Security groups should be used to manage access to resources.
- Domain Controller services should not be directly exposed to the public internet.
- Passwords and other sensitive information are excluded from public documentation.
- The principle of least privilege should be applied when assigning permissions.

## 17. Skills Demonstrated

- Windows Server administration
- Active Directory deployment
- Domain Controller configuration
- Active Directory forest and domain management
- Organizational Unit administration
- User account management
- Security group management
- DNS administration
- Static IP configuration
- Windows client domain integration
- Enterprise identity management
- Technical documentation

## 18. Project Outcome

A functional Active Directory domain environment was established using Windows Server 2022.

The environment provides a foundation for centralized user authentication, computer management, security policies, file services, and remote administration.

## 19. Next Project

[Project 03 — DNS and DHCP](../03-dns-and-dhcp/README.md)

Project 03 documents DNS administration, name resolution, network troubleshooting and DHCP role installation. DHCP scope and lease testing remain deferred.

---

[Return to Main Portfolio](../README.md)
