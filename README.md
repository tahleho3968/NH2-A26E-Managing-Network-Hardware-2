# Managing Network Hardware 2 – END Project (CNH2/A26E)

## Project Overview

| | |
|---|---|
| **Module Name** | Managing Network Hardware 2 |
| **Module Code** | C8-NH2-11 |
| **Assessment** | END Paper (CNH2/A26E) |
| **Semester** | Jan-Jun 2026 |
| **Total Marks** | 100 |
| **Duration** | 48 Hours |
| **Submission Date** | 13 May 2026 |

---

## Project Description

This project involves the design, configuration, and implementation of a secure and scalable enterprise network for **Brothers&Sisters Retail**, connecting its Head Office (HO) and Branch Office (BO). The network includes:

- Inter-VLAN routing (router-on-a-stick)
- Centralized DHCP server
- Wireless LAN Controller (WLC) with RADIUS authentication
- OSPF routing (Area 0)
- NAT/PAT for internet access
- ACLs for departmental security
- Layer 2 security features (port security, DHCP snooping, ARP inspection)

---

## Student Information

| | |
|---|---|
| **Name** | [Your Full Name] |
| **Student Number** | [Your Student Number] |
| **Surname** | [Your Surname] |
| **Submission Date** | 13 May 2026 |

---

## Repository Structure

```
NH2-A26E-Managing-Network-Hardware-2/
│
├── README.md
│
├── Documentation/
│   ├── Network_Topology.png
│   ├── Subnetting_Table.md
│   ├── VLAN_Table.md
│   ├── IP_Addressing_Scheme.md
│   └── ACL_NAT_OSPF_Summary.md
│
├── Screenshots/
│   ├── ospf_routes-And-routing_table.png
│   ├── dhcp_verify.png
│   ├── radius_auth.png
│   ├── pools.png
│   ├── Wireless-Client-Authentication(RADIUS).png
│   ├── wlc_controller_dashboard.png
│   ├── wlc_monitor_dashboard.png
│   ├── wlc_security_dashboard.png
│   ├── wlc_wireless_dashboard.png
│   ├── wlc_wlan_dashboard.png
│   ├── ping_tests(BO-PC-To-HO-PC).png
│   ├── ping_tests(BO-PC-To-Internet).png
│   ├── ping_tests(HR-PC-To-Sales-PC).png
│   └── ping_tests(Sales-PC-To-IT-PC).png
│
└── References/
    └── Question_Paper_NH2_A26E.pdf
```

---

## ⚠️ Important Note – No Packet Tracer File

**The original Packet Tracer (`.pkt`) configuration file is NOT included in this repository.**

**Reason:** The `.pkt` file contains personally identifiable information (PII) and sensitive configuration data including:
- Student name and student number embedded in device passwords
- Console and enable passwords
- RADIUS shared secret (`BroSis2026%`)
- Internal IP addressing scheme
- WLC credentials (`BroSis` / `BroSis2026%`)

To protect the integrity of the submission and comply with data protection best practices, the original Packet Tracer file has been omitted.

**Verification of Work:** All configuration details, IP addressing schemes, VLAN tables, OSPF, NAT, ACL implementations, and test results are fully documented in the `Documentation/` folder and verified through the screenshots in the `Screenshots/` folder.

**Reference:** The original assessment requirements can be found in `References/Question_Paper_NH2_A26E.pdf`.

---

## Network Topology

![Network Topology](Documentation/Network_Topology.png)

---

## Subnetting Summary

Parent Network: `192.168.64.0/24`

| Department | Subnet | CIDR | Usable Range | Broadcast |
|------------|--------|------|--------------|-----------|
| Sales | 192.168.64.0 | /26 | 1 – 62 | 192.168.64.63 |
| IT | 192.168.64.64 | /27 | 65 – 94 | 192.168.64.95 |
| Operations | 192.168.64.96 | /27 | 97 – 126 | 192.168.64.127 |
| Servers | 192.168.64.128 | /28 | 129 – 142 | 192.168.64.143 |
| HR | 192.168.64.144 | /28 | 145 – 158 | 192.168.64.159 |
| HO-BO WAN | 192.168.64.160 | /30 | 161 – 162 | 192.168.64.163 |

*Detailed subnetting table is available in `Documentation/Subnetting_Table.md`.*

---

## VLAN Configuration

| VLAN ID | Department | Ports |
|---------|------------|-------|
| 6 | Sales | Fa0/6-11 |
| 7 | HR | Fa0/12-17 |
| 8 | IT | Fa0/18-23 |

*Complete VLAN table is available in `Documentation/VLAN_Table.md`.*

---

## IP Addressing Highlights

| Device / Role | IP Address | Subnet |
|---------------|------------|--------|
| Sales Gateway (HO) | 192.168.64.1 | /26 |
| HR Gateway (HO) | 192.168.64.145 | /28 |
| IT Gateway (HO) | 192.168.64.65 | /27 |
| Server Gateway (HO) | 192.168.64.129 | /28 |
| BO LAN Gateway | 192.168.64.97 | /27 |
| HO-BO WAN (HO side) | 192.168.64.161 | /30 |
| HO-BO WAN (BO side) | 192.168.64.162 | /30 |
| HO-ISP (HO side) | 209.165.200.1 | /30 |
| HO-ISP (ISP side) | 209.165.200.2 | /30 |
| DHCP Server | 192.168.64.130 | /28 |
| RADIUS Server | 192.168.64.131 | /28 |
| WLC (BroSisWLC) | 192.168.64.66 | /27 |

*Complete IP addressing scheme is available in `Documentation/IP_Addressing_Scheme.md`.*

---

## Features Implemented

### ✅ Question 1 – Basic Device Configuration
- Device names configured on all routers and switches
- DNS lookup disabled on HO, BO, HO-Core, HO-Ext
- Encrypted password (Surname@StudentNumber)
- Console line password: `BroSis2026%`

### ✅ Question 2 – HO-Core & HO-Ext Switches
- VLANs 6, 7, 8 created
- Access ports assigned
- Trunk links configured
- Unused ports disabled

### ✅ Question 3 – Inter-VLAN Routing
- Router-on-a-stick on HO router
- First usable IP as default gateway for each VLAN
- DHCP relay on HO and BO
- HO-BO WAN and HO-ISP WAN addressing

### ✅ Question 4 – WLC and DHCP Server
- WLC: second usable IP in IT subnet (192.168.64.66)
- DHCP server: second usable IP in Server subnet (192.168.64.130)
- DHCP pools for all VLANs + Operations
- First 5 IPs excluded per subnet
- RADIUS server: third usable IP in Server subnet (192.168.64.131)

### ✅ Question 5 – LAPs, WLC, and RADIUS Server
- LAPs powered, renamed, and receive DHCP IPs
- WLC name: `BroSisWLC`
- WLC credentials: `BroSis` / `BroSis2026%`
- WLAN profiles: `Sales_WI-FI`, `HR_WI-FI`, `IT_WI-FI`
- RADIUS shared secret: `BroSis2026%` (port 1812)
- FlexConnect authentication
- RADIUS users: tom.tom, simon.simon, angie.angie

### ✅ Question 6 – OSPF Routing
- OSPF Area 0, Process ID 5 on all routers
- All directly connected networks advertised
- Passive interfaces on all LAN interfaces
- Default static route on HO to ISP
- Default route propagated via OSPF

### ✅ Question 7 – NAT Configuration
- Standard ACL 15 permits all internal networks
- PAT (overload) on HO Gi0/1/1 (ISP-facing)
- Inside interfaces: HO VLANs + HO-BO WAN

### ✅ Question 8 – Access Control Lists
- Extended ACL 105 prevents HR → Sales access
- All other traffic permitted

### ✅ Question 9 – Layer 2 Security
- Port security: max 2 MAC addresses (restrict mode)
- MAC address sticky learning
- DHCP snooping (trusted only on HO)
- Dynamic ARP Inspection (DAI)

### ✅ Question 10 – Clients
- All client PCs, laptops, and smart devices obtain IPs via DHCP

---

## Screenshots Evidence

| Screenshot | Description |
|------------|-------------|
| `ospf_routes-And-routing_table.png` | OSPF neighbor and routing table verification |
| `dhcp_verify.png` | DHCP client IP assignment verification |
| `radius_auth.png` | RADIUS server authentication status |
| `pools.png` | DHCP pools configured on DHCP server |
| `Wireless-Client-Authentication(RADIUS).png` | Wireless client connecting via RADIUS |
| `wlc_controller_dashboard.png` | WLC controller dashboard |
| `wlc_monitor_dashboard.png` | WLC monitoring dashboard |
| `wlc_security_dashboard.png` | WLC security configuration |
| `wlc_wireless_dashboard.png` | WLC wireless settings |
| `wlc_wlan_dashboard.png` | WLAN profiles on WLC |
| `ping_tests(BO-PC-To-HO-PC).png` | Branch Office to Head Office ping |
| `ping_tests(BO-PC-To-Internet).png` | Branch Office internet access via NAT |
| `ping_tests(HR-PC-To-Sales-PC).png` | ACL block test (HR → Sales fails) |
| `ping_tests(Sales-PC-To-IT-PC).png` | Inter-VLAN routing success |

---

## Verification Commands

| Purpose | Command |
|---------|---------|
| Show running config | `show running-config` |
| Show OSPF neighbors | `show ip ospf neighbor` |
| Show OSPF routes | `show ip route ospf` |
| Show NAT translations | `show ip nat translations` |
| Show ACLs | `show access-list` |
| Show VLANs | `show vlan brief` |
| Show port security | `show port-security` |
| Show DHCP bindings | `show ip dhcp binding` |

---

## Testing Results Summary

| Test | Expected Result | Status |
|------|----------------|--------|
| Sales PC → IT PC | ✅ Successful | PASS |
| Sales PC → HR PC | ✅ Successful | PASS |
| HR PC → Sales PC | ❌ Blocked by ACL 105 | PASS |
| HR PC → IT PC | ✅ Successful | PASS |
| BO PC → HO Server | ✅ Successful (OSPF) | PASS |
| BO PC → Internet | ✅ Successful (NAT) | PASS |
| PC DHCP Assignment | IP from correct subnet | PASS |
| WLC Connectivity | ✅ Successful | PASS |
| Wireless Authentication | RADIUS success | PASS |
| Port Security | Extra device blocked | PASS |

---

## Assessment Criteria Mapping

| Question | Topic | Marks |
|----------|-------|-------|
| Q1 | Basic Device Configuration | 7 |
| Q2 | HO-Core & HO-Ext Switches | 10 |
| Q3 | Inter-VLAN Routing | 11 |
| Q4 | WLC and DHCP Server | 9 |
| Q5 | LAPs, WLC and RADIUS Server | 27 |
| Q6 | OSPF Routing | 13 |
| Q7 | NAT Configuration | 5 |
| Q8 | Access Control Lists | 5 |
| Q9 | Layer 2 Security | 8 |
| Q10 | Clients | 5 |
| **Total** | | **100** |

---

## How to Review This Project

Since the Packet Tracer file is not included, you can review the project through:

1. **Documentation Folder** – Contains all design tables and configuration summaries
2. **Screenshots Folder** – Shows actual working configuration results
3. **Question Paper** – Reference for original requirements in `References/`

To recreate the configuration, follow the detailed steps in:
- `Documentation/Subnetting_Table.md`
- `Documentation/VLAN_Table.md`
- `Documentation/IP_Addressing_Scheme.md`
- `Documentation/ACL_NAT_OSPF_Summary.md`

---

## Author

**Network Engineer**  
Brothers&Sisters Retail  
*Managing Network Hardware 2 – END Project*  
Submission Date: 13 May 2026

---

## Acknowledgments

- Cisco Packet Tracer 8.2.2+
- Faculty of Engineering and Technology
- Turnitin Submission Platform

---

## License

This project is for educational purposes only. All rights reserved.

---

*For any questions regarding this implementation, please refer to the question paper or contact your module instructor.*
