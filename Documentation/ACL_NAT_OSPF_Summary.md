# ACL, NAT, and OSPF Summary

This document summarizes the Access Control Lists (ACLs), Network Address Translation (NAT), and OSPF routing configurations implemented on the HO and BO routers.

---

## 1. OSPF Routing (Question 6)

### OSPF Configuration Overview

| Parameter | Value |
|-----------|-------|
| OSPF Process ID | 5 |
| Area | 0 (Backbone Area) |
| Routers Configured | HO, BO, ISP |

### Networks Advertised

| Router | Networks Advertised | Interface Type |
|--------|---------------------|----------------|
| HO | 192.168.64.0/26 (Sales) | VLAN (Passive) |
| HO | 192.168.64.64/27 (IT) | VLAN (Passive) |
| HO | 192.168.64.128/28 (Servers) | VLAN (Passive) |
| HO | 192.168.64.144/28 (HR) | VLAN (Passive) |
| HO | 192.168.64.160/30 (HO-BO WAN) | Point-to-Point |
| BO | 192.168.64.96/27 (Operations) | LAN (Passive) |
| BO | 192.168.64.160/30 (HO-BO WAN) | Point-to-Point |
| ISP | 209.165.200.0/30 (HO-ISP WAN) | Point-to-Point |

### Passive Interfaces

All LAN interfaces (VLANs and BO LAN) are configured as **passive** to prevent unnecessary OSPF hello packets and improve security.

| Router | Passive Interfaces |
|--------|---------------------|
| HO | Gi0/0/0.6, Gi0/0/0.7, Gi0/0/0.8, Gi0/0/0.128 |
| BO | Gi0/0/0 |

### Default Route Propagation

| Configuration | Command / Purpose |
|---------------|-------------------|
| Default Static Route (HO to ISP) | `ip route 0.0.0.0 0.0.0.0 209.165.200.2` |
| OSPF Default Route Propagation | `default-information originate` on HO router |

---

## 2. NAT Configuration (Question 7)

### NAT Type: PAT (Port Address Translation)

| Parameter | Value |
|-----------|-------|
| ACL Number | 15 (Standard ACL) |
| ACL Purpose | Permit all internal networks |
| Inside Interfaces | HO VLAN interfaces (.6, .7, .8, .128) + HO-BO WAN (Gi0/1/0) |
| Outside Interface | HO Gi0/1/1 (facing ISP) |
| Public IP | ISP-assigned address on Gi0/1/1 |

### Standard ACL 15 – Permitted Networks

| Network | CIDR | Subnet Mask |
|---------|------|-------------|
| 192.168.64.0 | /26 | 255.255.255.192 |
| 192.168.64.64 | /27 | 255.255.255.224 |
| 192.168.64.96 | /27 | 255.255.255.224 |
| 192.168.64.128 | /28 | 255.255.255.240 |
| 192.168.64.144 | /28 | 255.255.255.240 |
| 192.168.64.160 | /30 | 255.255.255.252 |

### NAT Commands Summary

```cisco
! ACL to permit internal networks
access-list 15 permit 192.168.64.0 0.0.0.63
access-list 15 permit 192.168.64.64 0.0.0.31
access-list 15 permit 192.168.64.96 0.0.0.31
access-list 15 permit 192.168.64.128 0.0.0.15
access-list 15 permit 192.168.64.144 0.0.0.15
access-list 15 permit 192.168.64.160 0.0.0.3

! Define inside interfaces
interface Gi0/0/0.6
 ip nat inside
interface Gi0/0/0.7
 ip nat inside
interface Gi0/0/0.8
 ip nat inside
interface Gi0/0/0.128
 ip nat inside
interface Gi0/1/0
 ip nat inside

! Define outside interface
interface Gi0/1/1
 ip nat outside

! Enable PAT (overload)
ip nat inside source list 15 interface Gi0/1/1 overload
```

---

## 3. Access Control List (Question 8)

### ACL 105 – Prevent HR from Accessing Sales Network

| Parameter | Value |
|-----------|-------|
| ACL Number | 105 (Extended ACL) |
| ACL Type | Extended |
| Source | HR Network (192.168.64.144/28) |
| Destination | Sales Network (192.168.64.0/26) |
| Action | Deny |
| Default Rule | Permit all other traffic |

### Placement

| Router | Interface | Direction |
|--------|-----------|-----------|
| HO | Gi0/0/0.7 (HR VLAN subinterface) | Inbound |

### ACL Commands Summary

```cisco
! Create extended ACL to deny HR to Sales
access-list 105 deny ip 192.168.64.144 0.0.0.15 192.168.64.0 0.0.0.63
access-list 105 permit ip any any

! Apply ACL to HR VLAN subinterface (inbound)
interface Gi0/0/0.7
 ip access-group 105 in
```

### Traffic Impact

| Source | Destination | Action |
|--------|-------------|--------|
| HR (192.168.64.144/28) | Sales (192.168.64.0/26) | ❌ Denied |
| HR (192.168.64.144/28) | Any other network (IT, Servers, BO, Internet) | ✅ Permitted |
| Any other department | Any network (including Sales) | ✅ Permitted |

---

## 4. Verification Commands

| Purpose | Command |
|---------|---------|
| Check OSPF neighbors | `show ip ospf neighbor` |
| Check OSPF routes | `show ip route ospf` |
| Check NAT translations | `show ip nat translations` |
| Check NAT statistics | `show ip nat statistics` |
| Check ACL rules | `show access-list 105` |
| Check ACL interface assignment | `show ip interface Gi0/0/0.7` |

---

## 5. Summary Table

| Feature | Implementation |
|---------|----------------|
| OSPF Process ID | 5 |
| OSPF Area | 0 |
| Passive Interfaces | All LAN interfaces (HO VLANs + BO LAN) |
| Default Route Origin | HO router with `default-information originate` |
| NAT ACL | Standard ACL 15 |
| NAT Type | PAT (overload) |
| NAT Inside Interfaces | All VLAN subinterfaces + HO-BO WAN |
| NAT Outside Interface | HO Gi0/1/1 (to ISP) |
| Extended ACL | 105 |
| ACL Purpose | Block HR → Sales |
| ACL Direction | Inbound on HR subinterface (Gi0/0/0.7) |
