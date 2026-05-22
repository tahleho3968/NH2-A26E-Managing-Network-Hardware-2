# IP Addressing Scheme

This document outlines the IP address assignments for all network devices, interfaces, and servers across the Head Office (HO), Branch Office (BO), and ISP.

## Parent Network: 192.168.64.0/24

---

## 1. VLAN Subnets (Head Office)

| VLAN | Department | Subnet | Gateway (First Usable) | DHCP Excluded Range | WLC / Server IPs |
|------|------------|--------|------------------------|---------------------|------------------|
| 6 | Sales | 192.168.64.0/26 | 192.168.64.1 | 192.168.64.1 – 192.168.64.5 | N/A |
| 7 | HR | 192.168.64.144/28 | 192.168.64.145 | 192.168.64.145 – 192.168.64.149 | N/A |
| 8 | IT | 192.168.64.64/27 | 192.168.64.65 | 192.168.64.65 – 192.168.64.69 | WLC: 192.168.64.66 |
| Servers | N/A | 192.168.64.128/28 | 192.168.64.129 | 192.168.64.129 – 192.168.64.133 | DHCP: 192.168.64.130<br>RADIUS: 192.168.64.131 |
| Operations (BO) | N/A | 192.168.64.96/27 | 192.168.64.97 | 192.168.64.97 – 192.168.64.101 | N/A |

---

## 2. Router Interfaces

### HO Router (Head Office)

| Interface | Description | IP Address | Subnet Mask | CIDR | Connected To |
|-----------|-------------|------------|-------------|------|---------------|
| Gi0/0/0.6 | Sales VLAN Gateway | 192.168.64.1 | 255.255.255.192 | /26 | HO-Core (Trunk) |
| Gi0/0/0.7 | HR VLAN Gateway | 192.168.64.145 | 255.255.255.240 | /28 | HO-Core (Trunk) |
| Gi0/0/0.8 | IT VLAN Gateway | 192.168.64.65 | 255.255.255.224 | /27 | HO-Core (Trunk) |
| Gi0/0/0.128 | Server VLAN Gateway | 192.168.64.129 | 255.255.255.240 | /28 | HO-Core (Trunk) |
| Gi0/1/0 | HO-BO WAN Link (HO side) | 192.168.64.161 | 255.255.255.252 | /30 | BO Router (Serial) |
| Gi0/1/1 | HO-ISP WAN Link (HO side) | 209.165.200.1 | 255.255.255.252 | /30 | ISP Router |

### BO Router (Branch Office)

| Interface | Description | IP Address | Subnet Mask | CIDR | Connected To |
|-----------|-------------|------------|-------------|------|---------------|
| Gi0/0/0 | BO LAN Gateway | 192.168.64.97 | 255.255.255.224 | /27 | BO Switch |
| Gi0/1/0 | HO-BO WAN Link (BO side) | 192.168.64.162 | 255.255.255.252 | /30 | HO Router (Serial) |

### ISP Router

| Interface | Description | IP Address | Subnet Mask | CIDR | Connected To |
|-----------|-------------|------------|-------------|------|---------------|
| Gi0/1/1 | HO-ISP WAN Link (ISP side) | 209.165.200.2 | 255.255.255.252 | /30 | HO Router |

---

## 3. Servers (Server VLAN: 192.168.64.128/28)

| Device | IP Address | Usable # | Purpose |
|--------|------------|----------|---------|
| DHCP Server | 192.168.64.130 | 2nd Usable | Provides dynamic IPs to all VLANs and BO LAN |
| RADIUS Server | 192.168.64.131 | 3rd Usable | Authenticates wireless clients (WLC) |

---

## 4. Wireless LAN Controller (IT VLAN: 192.168.64.64/27)

| Device | IP Address | Usable # | VLAN | Notes |
|--------|------------|----------|------|-------|
| WLC (BroSisWLC) | 192.168.64.66 | 2nd Usable | 8 (IT) | Manages LAPs and WLAN profiles |

---

## 5. Lightweight Access Points (LAPs)

| LAP Name | IP Assignment | VLAN | Notes |
|----------|---------------|------|-------|
| LAP-Sales | DHCP from Server | 6 | Connected to HO-Ext |
| LAP-HR | DHCP from Server | 7 | Connected to HO-Ext |
| LAP-IT | DHCP from Server | 8 | Connected to HO-Core |

> All LAPs receive IP addresses automatically from the DHCP server as per Question 5(a).

---

## 6. Summary of First, Second, and Third Usable IPs

| Subnet | First Usable (Gateway) | Second Usable | Third Usable |
|--------|------------------------|---------------|---------------|
| Sales (0/26) | 192.168.64.1 | 192.168.64.2 | 192.168.64.3 |
| IT (64/27) | 192.168.64.65 | 192.168.64.66 (WLC) | 192.168.64.67 |
| HR (144/28) | 192.168.64.145 | 192.168.64.146 | 192.168.64.147 |
| Servers (128/28) | 192.168.64.129 | 192.168.64.130 (DHCP) | 192.168.64.131 (RADIUS) |
| Operations (96/27) | 192.168.64.97 | 192.168.64.98 | 192.168.64.99 |
| HO-BO WAN (160/30) | 192.168.64.161 (HO) | 192.168.64.162 (BO) | N/A |

---

## Notes

- All client PCs, laptops, and smart devices obtain IPs **automatically via DHCP** (Question 10).
- The first **5 IPs in each subnet are excluded** from DHCP pools (Question 4(d)).
- Default static route from HO to ISP: `209.165.200.2`.
- OSPF Area 0 advertises all directly connected networks (Question 6).
