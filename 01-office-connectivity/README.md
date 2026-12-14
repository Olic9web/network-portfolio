# Project 01: Office Connectivity

## Objective

Connect two office LANs through a dedicated routed link using IPv4 static routing.

## Lab environment

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- Cisco IOS static routes

## Network topology

![Original lab topology](топология.jpg)

| Device | Interface | IPv4 address | Default gateway |
|---|---|---|---|
| PC0 (Office A) | Fa0 | 192.168.1.10/24 | 192.168.1.1 |
| Router1 | Gi0/0 | 192.168.1.1/24 | — |
| Router1 | Gi0/1 | 10.0.0.1/24 | — |
| Router2 | Gi0/0 | 10.0.0.2/24 | — |
| Router2 | Gi0/1 | 192.168.3.1/24 | — |
| PC1 (Office B) | Fa0 | 192.168.3.10/24 | 192.168.3.1 |

## Configuration

- [Router1 configuration example](configs/Router1.txt)
- [Router2 configuration example](configs/Router2.txt)

These examples were reconstructed from the documented addressing and original static routes; they are not original running-configuration exports. Apply them to the corresponding interfaces and configure the PCs according to the table.

## Verification

The original lab documents successful ICMP connectivity between the offices. A received TTL of 126 is consistent with two routed hops if the sender's initial TTL was 128.

Useful commands for repeat testing:

```cisco
show ip interface brief
show ip route
```

From PC0: `ping 192.168.3.10`. From PC1: `ping 192.168.1.10`.

## Evidence

![Original ping result](пинг.jpg)

## Security and limitations

The exercise demonstrates basic routing, not WAN encryption or access control. The original Packet Tracer project file is not included; the reconstructed configuration examples have not been independently executed.
