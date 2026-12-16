[Portfolio](../README.md) · [Previous · Server installation](../01-windows-server-installation/README.md) · [Next · DNS and DHCP](../03-dns-and-dhcp/README.md)

# 02 · Active Directory and Windows client support

**Result — both workstations joined the domain and passed authentication and trust checks.** I built a single-domain forest on Windows Server 2022, organized accounts and repaired a trust problem on the virtual client.

The examples use `DC01`, `lab.example.test`, the short domain name `LAB` and `192.0.2.10` to protect lab identifiers.

## What I built

1. **Installed the server role.** I used Server Manager’s Add Roles and Features wizard to install Active Directory Domain Services (AD DS). This adds the software that stores directory objects such as users and computers.
2. **Created the domain.** I promoted DC01 to the first domain controller in a new forest. A forest is the top-level structure for related domains. Mine contains one domain. After the prerequisite checks, promotion and restart, I checked the roles in Server Manager.
3. **Configured DNS.** I used Windows DNS to host the AD-integrated zone. Clients look up service records to locate a domain controller. A successful public website lookup alone cannot verify that discovery works.
4. **Organized accounts.** In Active Directory Users and Computers, I created organizational units (OUs), users and security groups. An OU organizes objects for administration. A security group lets an administrator assign permissions to several users together.
5. **Joined the workstations.** I joined a physical Windows 10 computer and a Windows 11 Pro virtual machine running in UTM. I checked both user sign-in and computer trust.

## Repairing CLIENT02

**Symptom.** The Windows 11 VM had a domain trust problem. A domain member maintains its own authenticated connection to the domain controller, called a secure channel. A user account and a computer account can have different problems.

**Diagnosis.** The recorded checks showed that CLIENT02 used DC01 for DNS and that `nltest` located the domain controller. Discovery and computer trust require separate tests. The original cause of the broken trust remains unknown.

**Action.** From an elevated local administrator session on CLIENT02, I ran `Test-ComputerSecureChannel -Repair` with domain administrator credentials. The workstation remained joined throughout the repair.

**Verification.** The secure channel test returned `True` and domain authentication succeeded. I also verified the physical client independently.

| System | Recorded check | Outcome |
|---|---|---|
| DC01 | `dcdiag /q` | No errors reported during the check |
| CLIENT02 | IPv4 DNS and domain controller discovery | DNS pointed to `192.0.2.10`. Discovery returned `DC01.lab.example.test`. |
| CLIENT02 | Domain authentication and secure channel after repair | Sign-in passed and trust returned `True` |
| CLIENT01 | Domain authentication and secure channel | Sign-in passed and trust returned `True` |

### CLIENT02 after repair

![Windows 11 secure channel verification](screenshots/17-secure-channel-verification.png)

### CLIENT01 independent check

![Windows 10 domain authentication and secure channel verification](screenshots/18-client01-domain-verification.png)

## How to repeat the checks

These read-only commands are a verification guide. They do not rerun the repair. Review identifiers before sharing any output.

**On a joined workstation**, open PowerShell as administrator in the domain session being checked.

```powershell
$computer = Get-CimInstance Win32_ComputerSystem
$computer | Select-Object Name, Domain, PartOfDomain
Get-DnsClientServerAddress -AddressFamily IPv4
nltest "/dsgetdc:$($computer.Domain)"
whoami
Test-ComputerSecureChannel
```

Check membership first, then the active adapter’s DNS server and the controller returned by discovery. `whoami` identifies the current session. It cannot by itself prove a fresh online sign-in. The last command tests the workstation’s trust relationship.

**On DC01**, use an elevated PowerShell window with the management tools installed.

```powershell
Get-WindowsFeature AD-Domain-Services, DNS
Get-ADForest | Select-Object RootDomain, Domains
Get-ADDomain | Select-Object DNSRoot, NetBIOSName
Get-ADDomainController | Select-Object HostName, IPv4Address
Get-ADComputer -Filter * | Select-Object Name, Enabled
Get-DnsServerZone
dcdiag /q
```

Confirm the domain and zone match, check both computer objects and investigate any diagnostic errors. A computer object can remain in the directory even when the workstation has lost trust.

## Deployment evidence

| Stage | Existing screenshots |
|---|---|
| Role and promotion | [AD DS Installation Complete](screenshots/03-adds-installation-complete.png) · [Domain Controller Promotion](screenshots/04-domain-controller-promotion.png) · [Domain Controller Prerequisites](screenshots/05-domain-controller-prerequisites.png) · [Domain Controller Dashboard](screenshots/06-domain-controller-dashboard.png) |
| Directory administration | [Active Directory Domain](screenshots/07-active-directory-domain.png) · [Organizational Units](screenshots/08-organizational-units.png) · [Domain Users](screenshots/09-domain-users.png) · [Security Groups](screenshots/10-security-groups.png) |
| DNS and client joins | [DNS Configuration](screenshots/11-dns-configuration.png) · [Client 01 Domain Joined](screenshots/12-client01-domain-joined.png) · [Client 02 Domain Joined](screenshots/13-client02-domain-joined.png) |

## Still to demonstrate

- Record a group membership change and verify resource access with a standard test user.
- Apply a test Group Policy to a scoped OU and capture the client result.
- If the trust issue recurs, preserve the original error and relevant event timestamps before repair. The current evidence shows the recovery.

[Continue to DNS troubleshooting and DHCP preparation](../03-dns-and-dhcp/README.md)
