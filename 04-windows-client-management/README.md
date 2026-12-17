# Project 04 — Windows Client Management and Help Desk Troubleshooting

**Status:** In progress — password reset, account lockout recovery, and shared folder access with network drive mapping completed.

## Overview

This project simulates common Tier 1 help desk tickets in an Active Directory environment. It focuses on diagnosing user access issues, safely restoring access, and verifying the resolution on a domain-joined workstation.

## Lab environment

- Windows Server 2022 domain controller (DC01)
- Windows 11 Pro domain-joined workstation (CLIENT02)
- Active Directory Users and Computers (ADUC)
- Windows PowerShell and Active Directory PowerShell module
- Test user: John Smith (`jsmith`)

Identifying domain names are anonymized for publication. The example domain is `lab.example.test`.

## Ticket 01 — Forgotten domain password

**Reported issue (simulated):** An employee cannot sign in because they have forgotten their password.

**Resolution:**

1. Opened Active Directory Users and Computers on the domain controller.
2. Located the test account and selected **Reset Password**.
3. Set a temporary password and enabled **User must change password at next logon**.
4. Signed in on CLIENT02 using the temporary password and completed the required password change.
5. Verified the account identity and workstation hostname in PowerShell.

```powershell
whoami
hostname
```

**Result:** The user successfully signed in to CLIENT02 after changing the temporary password.

**Security practice:** Never record or publish passwords. In a production environment, verify the requester's identity and follow the organization's approved password reset and temporary credential delivery procedures.

## Ticket 02 — Domain account locked after failed sign-in attempts

**Reported issue (simulated):** An employee cannot sign in after repeatedly entering an incorrect password.

### 1. Check the domain account lockout policy

```powershell
Get-ADDefaultDomainPasswordPolicy | Select-Object LockoutThreshold,LockoutDuration,LockoutObservationWindow
```

The original lockout threshold was 0 (disabled), with 10-minute duration and observation window values.

For this controlled lab, configured the domain-wide policy:

```powershell
Set-ADDefaultDomainPasswordPolicy -Identity "lab.example.test" -LockoutThreshold 5 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00
```

| Setting | Verified value |
| --- | --- |
| Lockout threshold | 5 failed attempts |
| Lockout duration | 15 minutes |
| Observation window | 15 minutes |

In a production environment, changing a domain-wide policy requires appropriate authorization and change management.

### 2. Reproduce and diagnose the incident

Entered incorrect credentials on CLIENT02 in the controlled lab. Windows displayed an invalid-credentials delay; rather than assuming that the account was locked, checked the actual directory status on DC01.

```powershell
Get-ADUser -Identity jsmith -Properties LockedOut,BadPwdCount | Select-Object SamAccountName,LockedOut,BadPwdCount
```

Observed: `LockedOut = True`, `BadPwdCount = 5`.

### 3. Restore access

```powershell
Unlock-ADAccount -Identity jsmith
Get-ADUser -Identity jsmith -Properties LockedOut,BadPwdCount | Select-Object SamAccountName,LockedOut,BadPwdCount
```

Verified that `LockedOut = False` and `BadPwdCount = 0`.

### 4. Verify the resolution on the client

Signed in with the correct password and verified the workstation and user session.

```powershell
whoami
hostname
Get-Date
```

**Result:** The account was unlocked and access to CLIENT02 was restored.

## Ticket 03 — Shared folder access and NTFS permissions

**Scenario (simulated):** Provide authorized IT staff with access to departmental resources while preventing access by other employees.

### 1. Configure group-based access

Created a Global Security group named `IT-Share-Access` using Active Directory Users and Computers and added John Smith (`jsmith`). Maria Garcia (`mgarcia`) was used as the unauthorized test account.

Created `C:\CompanyShares\IT` and an example resource file, `IT-Resources.txt`.

### 2. Configure NTFS permissions

Disabled inheritance, converted inherited permissions into explicit entries, removed broad user permissions, and configured the following access:

| Principal | NTFS permissions |
| --- | --- |
| SYSTEM | Full Control |
| Administrators | Full Control |
| IT-Share-Access | Modify |

Applied departmental permissions to the folder, subfolders and files.

### 3. Publish and secure the SMB share

Used Server Manager → File and Storage Services → Shares → New Share → SMB Share – Quick to publish the IT folder. Configured access-based enumeration and SMB encryption, with offline caching disabled.

During verification, corrected the share ACL by removing Everyone and replacing an individual Administrator entry with the Administrators group.

| Principal | Final SMB share permissions |
| --- | --- |
| Administrators | Full Control |
| IT-Share-Access | Change |

The effective network access is constrained by both share and NTFS permissions.

### 4. Verify authorized and unauthorized access

On CLIENT02, signed in as John Smith and mapped the IT share using File Explorer → This PC → Map network drive, selecting drive I: and reconnect at sign-in. The anonymized network path is `\\DC01\IT`.

John Smith opened the shared resources and successfully created a test file. Signed out and tested direct UNC access as Maria Garcia; Windows denied access with a permissions error.

| Test | Observed result |
| --- | --- |
| Authorized user — open share and read files | Successful |
| Authorized user — create a file | Successful |
| Unauthorized user — direct UNC access | Denied |

The access tests occurred during the exercise; the final tightened share ACL was documented afterward. File deletion and a separate post-correction access retest were not documented.

**Security practice:** Assign permissions to security groups rather than individual employees, use least privilege, and test both permitted and denied access. A mapped drive is specific to a user session/profile and its absence alone does not prove access is denied.

## Evidence

Sanitized screenshots documenting the three completed help desk tickets.

### 01 — Successful password reset confirmation

![Successful password reset confirmation](screenshots/01-password-reset-success.png)

### 02 — Required password change at next sign-in

![Required password change at next sign-in](screenshots/02-password-change-required.png)

### 03 — Successful domain login verification

![Successful domain login verification](screenshots/03-successful-domain-login.png)

### 04 — Account lockout policy configuration

![Account lockout policy configuration](screenshots/04-account-lockout-policy.png)

### 05 — Confirmed account lockout

![Confirmed account lockout](screenshots/05-domain-account-locked.png)

### 06 — Account unlock and verification

![Account unlock and verification](screenshots/06-domain-account-unlocked.png)

### 07 — Successful login after account recovery

![Successful login after account recovery](screenshots/07-successful-login-after-unlock.png)

### 08 — AD security group membership

![AD security group membership](screenshots/08-file-share-security-group.png)

### 09 — NTFS permissions configuration

![NTFS permissions configuration](screenshots/09-ntfs-permissions-configured.png)

### 10 — Final SMB share permissions

![Final SMB share permissions](screenshots/10-smb-share-permissions.png)

### 11 — SMB share created in Server Manager

![SMB share created in Server Manager](screenshots/11-smb-share-created.png)

### 12 — Unauthorized access denied

![Unauthorized access denied](screenshots/12-unauthorized-access-denied.png)

### 13 — Authorized access and mapped drive

![Authorized access and mapped drive](screenshots/13-authorized-access-success.png)

## Skills demonstrated

- Active Directory password resets and forced password changes
- Domain account lockout policy configuration and verification
- PowerShell-based account diagnosis and recovery
- Distinguishing a client-side symptom from the actual account state
- End-user sign-in verification
- Help desk ticket documentation and security-aware troubleshooting
- AD security group management and least-privilege access
- SMB file sharing and NTFS permissions
- Network drive mapping and authorized/unauthorized access testing

## Next exercises

- Group Policy troubleshooting
- Remote client administration and connectivity troubleshooting

These exercises are planned; they are not represented as completed.
