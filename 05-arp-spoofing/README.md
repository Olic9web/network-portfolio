# Project 05: ARP Spoofing

**Lab 25 · 20 December 2026**

## Objective

Investigate how ARP trust can be abused within a local network and demonstrate why unencrypted FTP is vulnerable to traffic interception. This experiment was conducted in an isolated, self-owned VirtualBox lab.

## Lab environment

- VirtualBox internal network: `arp-lab`
- Ubuntu client and Ubuntu server (vsftpd)
- Kali Linux, Metasploit and Wireshark

## Network topology

```mermaid
flowchart TB
    C["Ubuntu client<br/>192.168.1.187/24"] --- N["VirtualBox internal network<br/>arp-lab · 192.168.1.0/24"]
    K["Kali Linux<br/>192.168.1.133/24"] --- N
    S["Ubuntu FTP server<br/>192.168.1.241/24"] --- N
```

| VM | IPv4 address | Role |
|---|---|---|
| Ubuntu client | 192.168.1.187/24 | FTP client |
| Kali Linux | 192.168.1.133/24 | Security testing and traffic analysis |
| Ubuntu server | 192.168.1.241/24 | FTP service |

## Lab workflow

1. Connected all three VMs to the same internal network and verified IP connectivity.
2. Recorded the client's original ARP entry for the FTP server.
3. Performed an ARP-spoofing experiment in the isolated lab using Metasploit's bidirectional mode.
4. Captured ARP and FTP traffic with Wireshark. A missing IPv4 address on Kali was identified and corrected during troubleshooting.
5. Established an FTP session with a disposable test account and verified that the server returned a successful login response.

## Findings

The initial ARP entry associated the server IP with its legitimate MAC address, `08:00:27:54:45:cb`. During the experiment, Wireshark recorded ARP replies advertising that IP with Kali's MAC address, `08:00:27:c3:fb:76`, along with duplicate-IP warnings.

The final FTP capture showed requests and responses in both directions. The following is a manually transcribed, sanitized excerpt from the original capture; account details are deliberately omitted.

| Frame | Direction | Observed FTP message |
|---|---|---|
| 901 | Server → client | 220 (vsFTPd 3.0.5) |
| 1074 | Client → server | USER [redacted] |
| 1078 | Server → client | 331 Please specify the password. |
| 1121 | Client → server | PASS [redacted] |
| 1125 | Server → client | 230 Login successful. |

The password was visible as plaintext in the original capture. The directory listing request also completed successfully (FTP response 226).

## Verification evidence

### Internal network configuration

![VirtualBox internal network configuration](evidence/01-network.png)

### Baseline ARP entry

![Original ARP entry on the Ubuntu client](evidence/06-original-arp.png)

### ARP observations

![Conflicting ARP advertisements observed in Wireshark](evidence/09-arp-spoofing.png)

### FTP directory listing

![Successful FTP directory listing](evidence/11-ftp-dir.png)

The original FTP credential screenshot and raw capture are not published. The available evidence documents observed ARP advertisements and bidirectional FTP traffic; a separate post-test ARP-cache dump is not included.

## Security considerations

ARP does not authenticate IP-to-MAC mappings. On managed networks, Dynamic ARP Inspection, DHCP snooping with appropriate trust settings, and segmentation can mitigate related risks. Encrypted application protocols such as SFTP protect data in transit even when traffic can be observed.

## Skills demonstrated

- IPv4 addressing and virtual network troubleshooting
- ARP and MAC-address analysis
- Packet capture and interpretation in Wireshark
- Identification of plaintext protocol exposure
- Documentation of security findings and mitigation measures
