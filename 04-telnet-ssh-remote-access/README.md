# Project 04: Telnet and SSH Remote Access

**Lab 20 · 14 December 2026**

## Objective

Configure remote administration on Cisco IOS and examine the security differences between Telnet and SSH using Wireshark.

## Lab environment

- GNS3 and Cisco IOS 12.4
- Ubuntu client in VirtualBox
- Wireshark
- OpenSSH client

## Network topology

```mermaid
flowchart LR
    C["Ubuntu client<br/>192.168.1.187"] ---|"192.168.1.0/24"| R["Cisco R1 · Fa0/0<br/>192.168.1.1"]
    C -->|"Telnet TCP 23 / SSH TCP 22"| R
```

## Configuration

The [sanitized running configuration](configs/R1.txt) contains the interface, local authentication, VTY and SSH settings. The lab password has been replaced with a placeholder.

```cisco
interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
ip domain name router.codeby
ip ssh version 2
!
line vty 0 15
 login local
 transport input telnet ssh
```

RSA host keys were generated during SSH setup. Both remote-access protocols are permitted on VTY lines 0–15 in the final configuration.

## Telnet traffic analysis

Wireshark captured bidirectional Telnet traffic between the Ubuntu client and R1 using TCP port 23.

Display filter:

```wireshark
tcp.port == 23
```

Telnet transmits application data without encryption. SSH provides encrypted remote administration. The original packet capture is not published because it may contain plaintext credentials.

## Verification

| Check | Result |
|---|---|
| Telnet traffic between client and R1 | Observed in Wireshark |
| SSH version 2 | Configured |
| Local VTY authentication | Configured |
| Telnet and SSH on VTY 0–15 | Configured |

An end-to-end SSH login after the final configuration change is not documented here.

## Evidence

![Telnet traffic in Wireshark](01-telnet-wireshark.png)

## Security and limitations

This is an isolated educational lab. Telnet is enabled for demonstration only. Production management should use supported SSH algorithms, protected credentials, restricted management access and least privilege.

