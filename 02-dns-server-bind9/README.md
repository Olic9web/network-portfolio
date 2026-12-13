# Project 02: Local DNS Server with BIND9

## Objective

Build a two-VM Linux lab, configure an authoritative DNS zone for local services, and verify forward and reverse name resolution after a reboot.

## Environment

- Oracle VirtualBox, bridged networking
- Ubuntu 24.04 LTS (server and client)
- BIND9, systemd-resolved, NetworkManager
- DNS tools: dig, named-checkconf, named-checkzone
- SSH and SCP for remote access and configuration export

## Network topology

```mermaid
flowchart TD
    G["LAN gateway: 192.168.1.1"] --- L["LAN: 192.168.1.0/24"]
    L --- S["DNS server / BIND9<br/>192.168.1.241/24"]
    L --- C["Ubuntu client<br/>192.168.1.187/24"]
    C -->|"DNS queries (port 53)"| S
```

| Node | Interface | IPv4 address | Role |
|---|---|---|---|
| DNS server | enp0s3 | 192.168.1.241/24 | Authoritative DNS |
| Client | enp0s3 | 192.168.1.187/24 | DNS client |

The client uses 192.168.1.241 as its DNS resolver. The final IPv4 settings are static.

## DNS zones

- Forward zone: `codeby.lessons`
- Reverse zone: `1.168.192.in-addr.arpa`

| Record | Type | Value |
|---|---|---|
| ns1.codeby.lessons. | A | 192.168.1.241 |
| ftp.codeby.lessons. | A | 192.168.1.241 |
| smb.codeby.lessons. | A | 192.168.1.241 |
| web.codeby.lessons. | A | 192.168.1.241 |
| www.codeby.lessons. | A | 192.168.1.241 |
| client.codeby.lessons. | A | 192.168.1.187 |

The zone includes SOA and NS records. Reverse lookup records map both lab IP addresses to their corresponding names. The lab uses multiple PTR records for the server IP to demonstrate the relationship between forward and reverse DNS. A production deployment would generally use a single canonical PTR name.

FTP, SMB and HTTP are represented by DNS records only; the application services themselves are outside this project's scope.

## Troubleshooting

| Symptom | Finding | Resolution |
|---|---|---|
| DNS query timeout and Destination Host Unreachable | Server's DHCP address changed from .241 to .242 | Restored the intended static server address and checked DHCP reservations |
| SERVFAIL for the local zone | BIND9 zone declaration pointed to an incorrect file path | Corrected the path and validated all configured zones with named-checkconf -z |
| Direct dig query succeeded, but ping by name failed | Client still used the old DNS server IP | Updated client DNS settings and reconnected the interface |
| Incorrect reverse lookup record format in the course example | A /24 reverse zone already contains the first three reversed octets | Used only the final octet (241 or 187) as the relative PTR owner |

## Validation

On the server:

```bash
sudo named-checkconf -z
sudo systemctl status bind9
```

On the client:

```bash
resolvectl status
dig @192.168.1.241 ns1.codeby.lessons
ping -c 4 ns1.codeby.lessons
dig +short ftp.codeby.lessons
dig +short smb.codeby.lessons
dig +short www.codeby.lessons
dig +short client.codeby.lessons
dig -x 192.168.1.241
dig -x 192.168.1.187
```

Observed results:

- Both primary zones passed configuration validation.
- The direct query returned NOERROR and an authoritative A answer.
- Reverse queries returned NOERROR and the expected PTR records for both machines.
- After restarting both VMs, the intended IP addresses and client DNS configuration persisted.
- Ping to ns1.codeby.lessons after reboot: 4/4 replies, 0% packet loss.

External recursive DNS resolution is not established by these tests.

## Configuration artifacts

Original exported configuration files (preserved as supplied):

- [named.conf.options](configs/named.conf.options)
- [named.conf.local](configs/named.conf.local)
- [Forward zone](configs/db.codeby.lessons)
- [Reverse zone](configs/db.1.168.192)

### Review notes and limitations

- The forward zone contains a duplicate, identical client A record. It is redundant, not a conflicting address.
- The forwarders block is commented out. External recursive resolution was not verified; the local authoritative DNS results do not depend on it.
- This is a lab configuration, not a hardened production deployment. Before deployment on an untrusted network, restrict query and recursion access to intended clients (or disable recursion for an authoritative-only server), restrict listening interfaces as appropriate, and review firewall rules.

## Verification screenshots

| Evidence | Screenshot |
|---|---|
| Forward and reverse zone validation | [named-checkconf -z](zone-validation.png) |
| BIND9 service after reboot | [Service status](02-bind9-service.png) |
| Client DNS configuration | [Resolver status](03-client-resolver.png) |
| Name resolution and connectivity after reboot | [Ping: 4/4 replies](04-ping-after-reboot.png) |
| Authoritative forward DNS response | [A record lookup](05-forward-lookup.png) |
| Reverse DNS response for the server | [Server PTR records](06-reverse-server.png) |
| Reverse DNS response for the client | [Client PTR record](07-reverse-client.png) |

### Forward resolution

![Authoritative DNS response](05-forward-lookup.png)

### Connectivity after reboot

![Successful ping after reboot](04-ping-after-reboot.png)

## Summary

This educational lab demonstrates Linux DNS deployment, forward and reverse zones, troubleshooting across network and DNS layers, persistence checks, and configuration export using SCP. It was completed using course materials and troubleshooting guidance.
