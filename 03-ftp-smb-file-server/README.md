# Project 03: FTP and SMB File Server

**Lab 18 · 13 December 2026**

## Objective

Extend the [DNS lab](../02-dns-server-bind9) with FTP and SMB services, verify file access, and configure Linux filesystem permissions.

## Lab environment

- Ubuntu 24.04 LTS on two VirtualBox VMs
- Bridged networking
- vsftpd 3.0.5, Samba, Linux users and groups
- BIND9

## Network topology

![Logical network topology](topology/network.svg)

Server: 192.168.1.241. Client: 192.168.1.187. Gateway: 192.168.1.1. The diagram shows logical service connections, not independently measured listening ports.

## Configuration

- [vsftpd.conf](configs/vsftpd.conf)
- [smb.conf](configs/smb.conf)

FTP is configured for local user authentication with anonymous access disabled. Global write access and TLS are disabled.

| SMB share | Path | Access policy |
|---|---|---|
| publick | /samba/public | Guest access, forced user nobody, Samba write permission enabled |
| private | /samba/private | Authenticated smbusers members; guest access disabled |

The original share name `publick` is retained to match the actual configuration. The private directory is owned by root:smbusers with mode 2770. The setgid bit enables group inheritance.

## Verification

```bash
sudo systemctl status vsftpd
sudo systemctl status smbd
sudo testparm -s
id user1
ls -ld /samba/private
sudo ls -l /samba/private/
```

Client FTP commands: `ftp 192.168.1.241`, `pwd`, `dir`, `get ftp-test.txt`.

| Check | Original lab result |
|---|---|
| FTP and Samba services | Active, enabled |
| FTP directory listing | 226 Directory send OK |
| FTP download | 226 Transfer complete; 16 bytes |
| Samba configuration parsing | testparm -s |
| Public share | Test file visible and openable |
| Private share | Authenticated access; test directory created |
| Private directory permissions | drwxrws--- (2770) |

## Evidence

![FTP download](screenshots/04-ftp-download.png)

![Private SMB directory permissions](screenshots/11-private-permissions.png)

Additional evidence is available in [screenshots/](screenshots/).

## Security and limitations

Plain FTP does not encrypt credentials; use SFTP or appropriately configured FTPS for sensitive transfers. Restrict guest shares to trusted networks. Samba write permission alone does not guarantee filesystem write access. Group inheritance was observed, but the new test directory had mode 2755, so group write permission was not inherited. Negative FTP/SMB authorization checks and guest write access were not separately verified.
