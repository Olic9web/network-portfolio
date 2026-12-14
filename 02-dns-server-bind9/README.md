# Project 02: Local DNS Server with BIND9

## Objective

Deploy a local authoritative DNS service, configure forward and reverse zones, and verify name resolution after a reboot.

## Lab environment

- Ubuntu 24.04 LTS server and client
- VirtualBox bridged networking
- BIND9, systemd-resolved, NetworkManager
- dig, named-checkconf, named-checkzone

## Network topology

```mermaid
flowchart LR
    C["Ubuntu client · 192.168.1.187"] -->|"DNS · TCP/UDP 53"| S["BIND9 · 192.168.1.241"]
```

Both machines use static IPv4 addresses in 192.168.1.0/24 on enp0s3. Gateway: 192.168.1.1. The client uses 192.168.1.241 as its DNS resolver.

## Configuration

- [named.conf.options](configs/named.conf.options)
- [named.conf.local](configs/named.conf.local)
- [Forward zone](configs/db.codeby.lessons)
- [Reverse zone](configs/db.1.168.192)

| DNS name | A record |
|---|---|
| ns1.codeby.lessons | 192.168.1.241 |
| ftp.codeby.lessons | 192.168.1.241 |
| smb.codeby.lessons | 192.168.1.241 |
| web.codeby.lessons | 192.168.1.241 |
| www.codeby.lessons | 192.168.1.241 |
| client.codeby.lessons | 192.168.1.187 |

Forward zone: codeby.lessons. Reverse zone: 1.168.192.in-addr.arpa. The reverse zone includes PTR records for both lab addresses. The service names are DNS records, not evidence that FTP, SMB or HTTP is running.

The published forward zone was cleaned up after the lab: the identical duplicate client A record was removed and the SOA serial increased from 3 to 4. The resulting records have the same meaning as the tested version.

## Verification

```bash
# Server
sudo named-checkconf -z
sudo systemctl status bind9

# Client
resolvectl status
dig @192.168.1.241 ns1.codeby.lessons
ping -c 4 ns1.codeby.lessons
dig -x 192.168.1.241
dig -x 192.168.1.187
```

| Check | Original lab result |
|---|---|
| Forward and reverse zone validation | Passed |
| Authoritative A lookup | NOERROR |
| Reverse lookups | Expected PTR records |
| Configuration persistence | Observed after restarting both VMs |
| Ping by hostname | 4/4 replies, 0% packet loss |

## Evidence

![Authoritative DNS response](05-forward-lookup.png)

![Successful ping after reboot](04-ping-after-reboot.png)

Additional evidence: [zone validation](zone-validation.png), [service status](02-bind9-service.png), [client resolver](03-client-resolver.png), [server PTR](06-reverse-server.png), [client PTR](07-reverse-client.png).

## Security and limitations

The original lab demonstrated local authoritative DNS; external recursive resolution was not verified. The cleaned-up forward zone has not been rerun. Multiple PTR records are retained for the exercise; a single canonical PTR is generally preferable. On an untrusted network, restrict query and recursion access and listening interfaces, or disable recursion for an authoritative-only service.
