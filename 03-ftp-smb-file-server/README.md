# Project 03: FTP and SMB File Server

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

## FTP configuration

Original configuration: [vsftpd.conf](configs/vsftpd.conf).

- IPv4 standalone listener; anonymous authentication disabled.
- Local Linux user authentication enabled.
- Global write access is not enabled; TLS is disabled.

Verified successful local-user login, directory listing and download of a 16-byte test file using extended passive mode (EPSV). The server returned `226 Transfer complete`.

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

The private directory is owned by root:smbusers. The setgid bit enables group inheritance. The newly created test directory was observed on the server with ownership user1:smbusers.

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

FTP upload and guest SMB write access were not tested. A separate negative SMB authorization test after the permission change was not performed. Linux permission denial for a non-member was observed. Group inheritance does not guarantee group write permissions on new files or directories; creation masks should be reviewed for collaborative use.

The configuration is for a trusted educational lab, not a production deployment. Plain FTP transmits credentials without TLS; use SFTP or appropriately configured FTPS for sensitive transfers. Restrict service access to intended clients and avoid exposing guest shares to untrusted networks.

## Evidence

Verification screenshots are prepared for publication; image links will be added after the files are uploaded.

## Summary

This lab demonstrates deploying network file services, authenticated file download, SMB access control, and troubleshooting filesystem permissions using course materials and guidance.
