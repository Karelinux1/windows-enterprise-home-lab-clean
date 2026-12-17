# Windows Enterprise Home Lab

> Identifying lab hostnames, domain names and private network addresses are anonymized for publication. Technical outcomes are unchanged.

## Overview

This repository documents my hands-on IT home lab projects focused on Windows Server administration, Active Directory, networking, PowerShell automation, and IT support.

The goal of this lab is to develop practical technical skills by building and managing a small enterprise-style Windows environment from the ground up.

Each project includes documentation, configuration steps, PowerShell commands, troubleshooting exercises, and screenshots demonstrating the work performed.

## Lab Environment

| **Component**           | **Configuration**                         |
| ----------------------- | ------------------------------------------ |
| Server Operating System | Windows Server 2022 Standard Evaluation   |
| Physical Client OS      | Windows 10                                 |
| Virtual Client OS       | Windows 11 Pro                             |
| Server Hardware         | MacBook Air 6,2 (Early 2014)               |
| Server RAM              | 8 GB                                       |
| Server Installation     | Boot Camp                                  |
| Virtualization          | UTM (Windows 11 client)                           |
| Domain Name             | lab.example.test                        |
| Directory Services      | Active Directory Domain Services |
| Network Services        | AD-integrated DNS; DHCP role installed, testing deferred                     |
| Administration          | Server Manager and PowerShell              |

## Projects

| **Project**                      | **Description**                                        | **Status**  |
| -------------------------------- | ------------------------------------------------------ | ----------- |
| [01 - Windows Server Installation](01-windows-server-installation/README.md) | Install and configure Windows Server 2022 | Completed |
| [02 - Active Directory](02-active-directory/README.md) | Deploy AD DS and integrate domain clients | Completed — both clients verified |
| [03 - DNS and DHCP](03-dns-and-dhcp/README.md) | DNS administration and DHCP role installation | DNS completed; DHCP testing deferred |
| [04 - Windows Client Management and Help Desk Troubleshooting](04-windows-client-management/README.md) | Password resets, account lockout recovery, SMB/NTFS permissions, and network drive mapping | In progress — three scenarios completed |
| 05 - Group Policy                | Configure centralized client policies                  | Planned     |
| 06 - File Server                 | Configure shared folders and permissions               | Planned     |
| 07 - PowerShell                  | Automate common administrative tasks                   | Planned     |
| 08 - Help Desk Scenarios | Document realistic IT support tickets | CLIENT02 trust repair performed; documentation planned |
| 09 - Security and Backup         | Practice account security and recovery                 | Planned     |
| 10 - Remote Administration       | Manage computers remotely                              | Planned     |

## Technical Skills

The lab develops practical experience with the following skills; see project status above for completed work:

- Windows Server 2022 administration
- Active Directory user and group management
- DNS and DHCP configuration
- Windows client domain integration
- Group Policy Objects (GPO)
- File sharing and NTFS permissions
- PowerShell scripting
- Network troubleshooting
- Windows security and administration
- IT documentation and ticket resolution

## Network Architecture

The current environment includes:

- DC01 — Windows Server 2022 and Active Directory
- CLIENT01 — Physical Windows 10 domain-joined workstation
- CLIENT02 — Virtual Windows 11 Pro domain-joined workstation

A network diagram will be added as the lab develops.

## Documentation and Evidence

Each project will contain:

- Project overview and objectives
- Step-by-step implementation instructions
- Configuration details
- PowerShell commands and scripts
- Troubleshooting documentation
- Screenshots of completed tasks
- Verification results

## Learning Approach

This is an ongoing hands-on learning project. Configurations, troubleshooting experiences, and project results will be documented as they are completed.

The objective is to demonstrate practical IT administration skills through real implementation and documented results.

**Project Status:** In Progress
