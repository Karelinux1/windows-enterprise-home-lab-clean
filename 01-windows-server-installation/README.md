[Portfolio](../README.md) · [Next · Active Directory](../02-active-directory/README.md)

# 01 · Installing Windows Server 2022 on a MacBook Air

**Result — installation complete.** I set up a physical Windows server, verified connectivity and prepared it to host Active Directory. The first network tests produced conflicting results, so I checked the individual services the server needed.

## Hardware and installation

| Component | Lab configuration |
|---|---|
| Computer | Early 2014 Intel MacBook Air (MacBookAir6,2), 8 GB RAM, internal SSD |
| Preparation | macOS Big Sur, Boot Camp Assistant, USB installation media |
| Operating system | Windows Server 2022 Standard Evaluation with Desktop Experience |
| Network | Wi-Fi, manually assigned IPv4 address |

1. **Prepare the disk.** I used Boot Camp Assistant to partition the internal SSD for Windows. Boot Camp handled disk preparation. Windows Server runs directly on the Mac hardware.
2. **Install Windows Server.** I used USB installation media and installed the Desktop Experience edition on the Windows partition. This edition includes the graphical desktop and Server Manager.
3. **Bring up the hardware.** I started the Boot Camp driver installer and verified that Windows detected the Wi-Fi adapter and connected to the network.
4. **Prepare the server.** I set the computer name, shown here as `DC01`, and opened Server Manager to check the dashboard. Windows Update reported that the server was up to date at setup time.
5. **Configure networking.** I tested connectivity, assigned a static address and checked connectivity again. A stable address gives clients a consistent destination for DNS queries.

This is a record of my installation. I did not retain a verified list of USB file substitutions or driver versions. A repeat build would need those details and a backup before repartitioning.

## Initial network settings

These anonymized values describe the server **before domain promotion**. They are examples for documentation.

| Setting | Value | Purpose |
|---|---|---|
| Server IPv4 | `192.0.2.10/24` | Stable address on the local subnet |
| Subnet mask | `255.255.255.0` | Identifies which addresses are local |
| Gateway | `192.0.2.1` | Routes traffic outside the subnet |
| Initial DNS | `192.0.2.1` | Router resolver during preparation |

After promotion, Windows DNS hosted the domain zone. CLIENT02 used DC01 for DNS. The server’s own current resolver order still needs a fresh check.

**Open check** — confirm that the router cannot lease the static server address to another device. A router reservation was never confirmed.

## Troubleshooting · External ping timed out

I checked the local route, an external TCP port and a DNS query separately.

| Test during setup | Recorded result | Interpretation |
|---|---|---|
| `ping 192.0.2.1` | Replies received | The local gateway responded. |
| `ping 1.1.1.1` and `ping 8.8.8.8` | Both timed out | No echo replies came back. The cause remains unknown. |
| `Test-NetConnection 1.1.1.1 -Port 443` | TCP succeeded | An external service port was reachable by address. |
| `Test-NetConnection microsoft.com -Port 443` | TCP succeeded | The hostname resolved and the TCP connection opened. |
| `nslookup microsoft.com. 1.1.1.1` | Name resolved | The specified external DNS resolver answered directly. |

**Decision** — I continued with server setup. Ping uses ICMP echo requests. A missing echo reply alone could not establish an internet outage, and I had successful TCP and DNS results. The port test did not check an entire web page.

## Repeatable checks

Run in PowerShell on the server to inspect the current build and network. These are reference commands. The table above records the original observations.

```powershell
hostname
Get-ComputerInfo | Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
Get-NetAdapter | Select-Object Name, Status, LinkSpeed
Get-NetIPConfiguration
Get-DnsClientServerAddress -AddressFamily IPv4
```

Check that the active adapter is up, the IPv4 address matches the network plan and the gateway is on the same subnet. Review DNS against the server’s current role.

## Installation evidence

![Server Manager dashboard after setup](screenshots/02-server-manager-dashboard.png)

The dashboard documents the running management console. The partitioning process and initial connection tests are recorded in the notes above.

[Continue to domain deployment and client verification](../02-active-directory/README.md)
