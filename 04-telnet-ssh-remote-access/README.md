# Project 04: Telnet and SSH Remote Access

**Lab 20 · 14 December 2026**

## Objective

Configure remote administration on Cisco IOS, examine plaintext Telnet traffic in Wireshark, and explore SSH server setup and connectivity troubleshooting on Ubuntu.

## Lab environment

- GNS3 with an emulated Cisco router running IOS 12.4
- Ubuntu client in VirtualBox, connected to the GNS3 lab through a Generic Driver adapter
- Wireshark for packet analysis
- OpenSSH client and server

```mermaid
flowchart LR
    C["Ubuntu client<br/>192.168.1.187"] ---|"192.168.1.0/24"| R["Cisco R1 · Fa0/0<br/>192.168.1.1"]
    C -->|"Telnet TCP 23 / SSH TCP 22"| R
    W["Wireshark"] -.->|"Link capture"| C
```

The diagram represents the logical Cisco remote-access lab, not the separate Ubuntu SSH-server test.

## Cisco configuration

The [sanitized running configuration](configs/R1.txt) contains the actual interface, VTY and SSH settings. The original lab password has been replaced with a placeholder.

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

The local lab account had privilege level 15. RSA host keys were generated during SSH setup; the keys themselves are not included in the running-configuration export.

Useful verification commands:

```cisco
show ip ssh
show crypto key mypubkey rsa
show running-config
```

## Telnet traffic analysis

A Telnet connection from the Ubuntu client to R1 was captured in Wireshark. The packet list showed bidirectional TCP traffic between 192.168.1.187 and 192.168.1.1 on server port 23.

Display filter:

```wireshark
tcp.port == 23
```

Follow TCP Stream can reconstruct the application data. Telnet does not encrypt credentials or commands. The original packet capture is not published because it may contain plaintext authentication data.

## SSH on Cisco

SSH version 2 and local user authentication were configured on R1. The modern OpenSSH client initially failed to negotiate algorithms with the legacy IOS image. Lab-only compatibility options were used to reach the authentication stage.

The older key-exchange and host-signature algorithms are unsuitable for production. A modern device or supported IOS image should be used instead of enabling weak algorithms globally.

The final running configuration permits both Telnet and SSH for the exercise. A successful SSH login after the final VTY change was not independently documented in the available evidence.

## Ubuntu SSH server

OpenSSH server installation was performed as an additional exercise:

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
systemctl status ssh
ss -lntp | grep :22
ip -br a
```

These are setup and diagnostic commands, not a claim that every check succeeded.

A connection attempt from Windows failed with a destination-host-unreachable result. The VirtualBox Generic Driver connection to GNS3 may have isolated the virtual machine from the Windows host. A separate Host-only adapter was proposed, but the fix and successful Windows-to-Ubuntu SSH login were not verified.

## Troubleshooting

| Symptom | Finding / action |
|---|---|
| Broadcast packets in Wireshark | ARP requests rather than Telnet; applied the TCP port 23 filter |
| SSH algorithm negotiation failure | Legacy IOS and modern OpenSSH compatibility mismatch; used lab-specific options |
| SSH password rejected | Checked the Cisco local username; the correct lab account was admin1 |
| Ubuntu package installation errors | Corrected the package name and apt command syntax |
| Windows could not reach Ubuntu | Network reachability failed; investigate addressing and VirtualBox adapter modes |
| Telnet unavailable after SSH configuration | The SSH-only VTY transport setting was replaced with `transport input telnet ssh` |

## Verification

| Test | Result |
|---|---|
| Telnet connection to R1 | Observed |
| Wireshark capture of TCP port 23 | Observed |
| SSH version 2 configuration | Confirmed in final running config |
| Local authentication on VTY 0–15 | Confirmed in final running config |
| Both Telnet and SSH allowed on VTY 0–15 | Confirmed in final running config |
| Final login over both protocols after configuration change | Not independently verified |
| Windows-to-Ubuntu SSH | Not verified; network reachability issue |

## Security notes

This is an isolated educational lab, not a production configuration. Telnet is deliberately enabled to demonstrate the absence of encryption. In production, disable Telnet, use supported SSH algorithms, restrict management access, and use appropriately protected credentials with least privilege. Do not reuse the lab password or upload unredacted packet captures, private keys or authentication screenshots.

## Evidence

Screenshots captured during the lab on 14 December 2026:

| # | Screenshot | What it demonstrates |
|---|---|---|
| 1 | [Telnet traffic in Wireshark](01-telnet-wireshark.png) | Bidirectional Telnet traffic between the client and R1 |
| 2 | [SSH negotiation error](02-ssh-negotiation-error.png) | Legacy algorithm incompatibility |
| 3 | [SSH authentication prompt](03-ssh-authentication-prompt.png) | Algorithm negotiation completed; successful authentication is not shown |
| 4 | [Windows SSH connectivity test](04-windows-ssh-unreachable.png) | Destination host unreachable during TCP port 22 testing |

### Telnet traffic capture

![Telnet traffic in Wireshark](01-telnet-wireshark.png)

### SSH troubleshooting

![SSH negotiation error](02-ssh-negotiation-error.png)

![SSH authentication prompt](03-ssh-authentication-prompt.png)

![Windows connectivity test](04-windows-ssh-unreachable.png)

## Summary

The lab demonstrates configuring Cisco remote access, inspecting Telnet traffic, comparing Telnet and SSH, and troubleshooting basic SSH connectivity with course materials and guidance.
