# 06 — Network Hardening (Cisco IOS)

## Objective

Harden a small segmented office network while preserving legitimate connectivity and restricting management access to the administrator's workstation.

**Environment:** Cisco Packet Tracer, Cisco IOS, one Cisco 2911 router, three Cisco 2960 switches, three PCs and an internal web server.  
**Lab:** Codeby Computer Networks — Lab 27, December 2026.

## Network topology

```mermaid
flowchart TD
    R1["R1 · Router-on-a-stick"]
    SW1["SW1 · Distribution"]
    SW2["SW2 · Access"]
    SW3["SW3 · Access"]
    R1 ---|"802.1Q trunk · VLANs 10,20,30,40"| SW1
    SW1 ---|"Trunk"| SW2
    SW1 ---|"Trunk"| SW3
    SW2 ---|"Fa0/2 · VLAN 10"| PC0["PC0 · DHCP"]
    SW2 ---|"Fa0/3 · VLAN 20"| PC1["PC1 · DHCP"]
    SW3 ---|"Fa0/2 · VLAN 30"| S["Internal web server"]
    SW3 ---|"Fa0/3 · VLAN 40"| PC2["PC2 · Administrator"]
```

| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | User network | 192.168.10.0/24 | 192.168.10.1 |
| 20 | User network | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Internal server | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Management | 192.168.40.0/24 | 192.168.40.1 |
| 999 | Unused switch ports | Not routed | — |

| Device | IPv4 address | Assignment |
|---|---|---|
| R1 | 192.168.40.1 | Management gateway |
| SW1 | 192.168.40.2 | VLAN 40 SVI |
| SW2 | 192.168.40.3 | VLAN 40 SVI |
| SW3 | 192.168.40.4 | VLAN 40 SVI |
| PC2 | 192.168.40.10 | Static |
| PC0 | 192.168.10.11 | DHCP |
| PC1 | 192.168.20.11 | DHCP |
| Web server | 192.168.30.10 | Static |

## Hardening controls and design decisions

| Control | Implementation | Purpose |
|---|---|---|
| Secure remote management | SSH v2, RSA 2048-bit keys, local authentication, Telnet disabled on VTY lines | Encrypt administrative sessions |
| Management ACL | Only 192.168.40.10 permitted on VTY lines | Restrict remote administration to PC2 |
| Administrative accounts | Local administrator and separate enable secrets; console authentication | Protect privileged access |
| Session limits | VTY idle timeout 5 minutes; SSH authentication timeout 30 seconds; 3 retries | Limit idle sessions and repeated login attempts |
| Unused interfaces | Assigned to VLAN 999 and administratively shut down on switches; unused router interfaces shut down | Reduce exposed interfaces |
| DHCP Snooping | Enabled for VLANs 10–40; uplink Fa0/1 trusted; Option 82 insertion disabled | Block unauthorized DHCP server messages on client-facing ports |
| DHCP rate limiting | 10 packets per second on SW2/SW3 access ports | Limit excessive DHCP traffic |
| Port Security | Sticky MAC, one MAC per access port, violation mode restrict on SW2/SW3 | Limit unauthorized devices without disabling the whole port |
| STP protection | PortFast and BPDU Guard on SW2/SW3 endpoint ports | Protect against unexpected BPDUs at the network edge |
| Dynamic ARP Inspection | Enabled on SW2 VLANs 10 and 20, using DHCP Snooping bindings | Validate ARP traffic on DHCP-based client VLANs |
| Discovery protocols | CDP disabled | Reduce unnecessary device information exposure |

DAI was scoped to the DHCP-based VLANs on SW2. Static-address devices in VLANs 30 and 40 would need appropriate ARP ACLs or static bindings before extending inspection. This avoids disrupting legitimate static hosts. Management access filtering is separate from inter-VLAN routing policy; this lab does not claim complete traffic isolation between VLANs.

### Representative configuration

Management ACL and VTY policy:

```cisco
ip access-list standard MGMT_ACL
 permit host 192.168.40.10
 deny any
exit
ip ssh version 2
ip ssh time-out 30
ip ssh authentication-retries 3
line vty 0 15
 login local
 transport input ssh
 access-class MGMT_ACL in
 exec-timeout 5 0
exit
```

Example access-switch controls (SW2):

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10,20,30,40
no ip dhcp snooping information option

interface fastEthernet 0/1
 ip dhcp snooping trust
 ip arp inspection trust
exit

interface range fastEthernet 0/2 - 3
 ip dhcp snooping limit rate 10
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
exit

ip arp inspection vlan 10,20
```

These snippets document the relevant controls rather than a complete device configuration. Credentials and generated keys are intentionally excluded.

## Verification

| Test | Result |
|---|---|
| DHCP release/renew on VLANs 10 and 20 | Valid IP addresses and default gateways obtained |
| SW2 DHCP Snooping bindings | Two bindings for Fa0/2 and Fa0/3 |
| SW2 Port Security sticky MAC table | One learned secure MAC per endpoint |
| SW2 DAI status | Enabled and active in VLANs 10 and 20 |
| PC0 → PC1 ping | 4/4 replies in final test |
| PC0 → web server ping | 4/4 replies in final test |
| PC0 → SW1 SSH | Connection refused |
| PC2 → SW1, SW2, SW3 and R1 SSH | Successful administrative logins during the lab |
| R1 SSH status | Enabled, version 2.0 |

### Evidence

**1. DHCP Snooping bindings and sticky MAC addresses on SW2**

![DHCP and Port Security](evidence/01-dhcp-port-security-cropped.webp)

**2. Dynamic ARP Inspection active on VLANs 10 and 20**

![DAI status](evidence/02-dai-cropped.webp)

**3. Successful ping tests and rejected user SSH connection**

![Connectivity and management ACL](evidence/03-connectivity-acl-cropped.webp)

**4. Administrator SSH connection to SW1**

![Administrator SSH](evidence/04-admin-ssh-cropped.webp)

**5. SSH status on R1**

![Router SSH status](evidence/05-router-ssh-cropped.webp)

## Limitations

- Packet Tracer did not accept the `no ip http server` command on SW1. HTTP service disablement is therefore not verified on that switch.
- DAI and Port Security configuration status was checked, but no dedicated ARP poisoning or unauthorized-device attack simulation is claimed.
- This is an educational simulation. The original Packet Tracer project file is not included in this repository entry.

## Skills demonstrated

VLAN segmentation, router-on-a-stick, DHCP, Cisco IOS hardening, SSH, ACLs, switch port security, DHCP Snooping, Dynamic ARP Inspection, STP edge protection, network troubleshooting and verification.
