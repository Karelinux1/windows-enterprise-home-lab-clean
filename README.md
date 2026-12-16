# Windows enterprise home lab

**Karel Castillo · CompTIA A+ certified · IT support portfolio**

I built a Windows domain on a repurposed MacBook Air and joined two workstations, one physical and one virtual. This personal lab lets me practice a common help desk task — working out whether a sign-in problem involves network access, name resolution or the computer’s trust relationship with the domain.

**Featured case · [Restoring trust on a Windows 11 workstation](02-active-directory/README.md#repairing-client02)**  
I repaired the workstation’s secure channel in PowerShell without removing it from the domain. I then verified domain authentication and checked that the trust test returned `True`.

## Project guide

| Project | What I tested | Outcome |
|---|---|---|
| [01 · Windows Server installation](01-windows-server-installation/README.md) | Physical installation, Wi-Fi, static IPv4 and connectivity | Server operational. TCP and DNS tests succeeded despite external ping timeouts. |
| [02 · Active Directory](02-active-directory/README.md) | Domain setup, users, groups, Windows 10 and 11 clients | Both clients passed authentication and trust checks. |
| [03 · DNS and DHCP](03-dns-and-dhcp/README.md) | Host names, aliases, reverse lookups and client cache | DNS exercises complete. DHCP role installed, service disabled. |

## How the lab connects

```mermaid
flowchart TD
    A["CLIENT01 · Windows 10 · physical"] -->|DNS lookup| D["Windows DNS"]
    B["CLIENT02 · Windows 11 Pro · UTM VM"] -->|DNS lookup| D
    A -->|Domain sign-in| S["Active Directory Domain Services"]
    B -->|Domain sign-in| S
    subgraph DC["DC01 · Windows Server 2022 · MacBook Air"]
        D
        S
    end
```

DNS helps a workstation find the domain controller. Active Directory then checks the user’s identity. Both services run on DC01. The arrows show service use. Physical cabling and VM network mode are outside the diagram.

The existing network handles address assignment. I left Windows DHCP disabled to avoid running two competing services. Hostnames, the domain and local addresses in the text are examples.

## Next demonstrations

- **04 · Client management** — compare a domain sign-in with a local sign-in and document the difference using `whoami`.
- **05 · Group Policy** — target a test organizational unit and verify the applied policy with `gpresult`.
- **06–10 · Roadmap** — file permissions, PowerShell automation, help desk case notes, backup and recovery, and remote administration.

I keep each project’s README beside its screenshots. I add new project folders as evidence becomes available.
