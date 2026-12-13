# Project 03: FTP and SMB File Server

**Lab 18 · 13 December 2026**

## Objective

Extend the [previous DNS lab](../02-dns-server-bind9) with FTP and SMB services, verify file access, and troubleshoot Linux permissions.

## Lab environment

- Ubuntu 24.04 LTS on two VirtualBox VMs, bridged networking
- vsftpd 3.0.5, Samba, Linux users and groups
- Existing BIND9 DNS server

```mermaid
flowchart TD
    G["Gateway 192.168.1.1"] --- L["LAN 192.168.1.0/24"]
    L --- S["Ubuntu server: 192.168.1.241"]
    L --- C["Ubuntu client: 192.168.1.187"]
    C -->|"FTP: TCP 21 + data connection"| S
    C -->|"SMB: TCP 445"| S
    S --- P["publick: /samba/public"]
    S --- R["private: /samba/private"]
```

![Logical topology](topology/network.svg)

The server and client addresses are visible in the FTP connection and Samba service evidence. The SVG is a logical diagram; the physical topology and actual listening ports were not independently verified in the captured screenshots.

## FTP configuration

Original configuration: [vsftpd.conf](configs/vsftpd.conf).

- IPv4 standalone listener; anonymous authentication disabled.
- Local Linux user authentication enabled.
- Global write access is not enabled; TLS is disabled.

Verified directory listing and download of a 16-byte test file using extended passive mode (EPSV) and binary mode. The server returned `226 Transfer complete`. The remote working directory was `/home/olic9`, consistent with the local account; the precise login exchange is not captured.

```bash
# Server
sudo systemctl status vsftpd
echo "FTP test CODEBY" > /home/olic9/ftp-test.txt

# Client
ftp 192.168.1.241
```

FTP session commands: `pwd`, `dir`, `get ftp-test.txt`.

## Samba configuration

Original configuration: [smb.conf](configs/smb.conf).

| Share | Path | Access policy |
|---|---|---|
| publick | /samba/public | Guest access, forced user nobody, Samba write permission enabled |
| private | /samba/private | Authenticated members of smbusers; guest access disabled |

The name `publick` is preserved from the original lab configuration. The user `user1` belongs to `smbusers`.

## Troubleshooting

| Symptom | Finding | Resolution |
|---|---|---|
| FTP URL opened a web browser instead of a login dialog | Windows handed the URL to Chrome | Used the Linux FTP client for verification |
| FTP returned 530 Login incorrect | Attempted login using the Samba account | Authenticated with the local server account |
| Private SMB directory returned Permission denied when creating a folder | Directory mode 0755 prevented group writes | Set mode 2770 on /samba/private |
| Local non-member could not list the private directory | Other-user permissions were removed | Used sudo for administrative verification; did not relax permissions |

The private directory is owned by root:smbusers. The setgid bit enables group inheritance. The newly created `test` directory was observed on the server with ownership `user1:smbusers` and mode `2755` (`drwxr-sr-x`), so its group does not have write permission. Group inheritance and group write access are distinct.

## Verification

| Test | Result |
|---|---|
| vsftpd service | Active, enabled |
| FTP directory listing | 226 Directory send OK |
| FTP file download | 226 Transfer complete; 16 bytes received |
| smbd service | Active, enabled |
| Samba configuration | Parsed with testparm -s |
| Public SMB resource | Test file visible and openable |
| Private SMB resource | Authenticated access; test directory created |
| Linux permissions | drwxrws--- (2770) on private directory |

Useful server checks:

```bash
sudo systemctl status vsftpd
sudo systemctl status smbd
sudo testparm -s
id user1
ls -ld /samba/private
sudo ls -l /samba/private/
```

## Limitations and security notes

Anonymous FTP login rejection and FTP upload rejection are configured but were not separately verified. Guest SMB write access was not tested. A separate negative SMB authorization test after the permission change was not performed. Linux permission denial for a non-member was observed. Group inheritance does not guarantee group write permissions on new files or directories; creation masks should be reviewed for collaborative use.

The configuration is for a trusted educational lab, not a production deployment. Plain FTP transmits credentials without TLS; use SFTP or appropriately configured FTPS for sensitive transfers. Restrict service access to intended clients and avoid exposing guest shares to untrusted networks.

## Evidence

All 11 verification screenshots captured on 13 December 2026 are available in [screenshots/](screenshots/).

| # | Screenshot |
|---|---|
| 1 | [vsftpd service status](screenshots/01-vsftpd-status.png) |
| 2 | [FTP connection](screenshots/02-ftp-connect.png) |
| 3 | [FTP directory listing](screenshots/03-ftp-directory.png) |
| 4 | [FTP download](screenshots/04-ftp-download.png) |
| 5 | [Test file creation on server](screenshots/05-ftp-test-file.png) |
| 6 | [Samba service status](screenshots/06-samba-status.png) |
| 7 | [Public share listing](screenshots/07-public-share.png) |
| 8 | [Public file opened](screenshots/08-public-file.png) |
| 9 | [Private share listing](screenshots/09-private-share.png) |
| 10 | [Private directory ownership and user group](screenshots/10-private-group.png) |
| 11 | [Private directory permissions](screenshots/11-private-permissions.png) |

### FTP download

![Successful FTP download](screenshots/04-ftp-download.png)

### Private SMB directory permissions

![Private directory mode 2770](screenshots/11-private-permissions.png)

## Summary

This lab demonstrates deploying network file services, authenticated file download, SMB access control, and troubleshooting filesystem permissions using course materials and guidance.
