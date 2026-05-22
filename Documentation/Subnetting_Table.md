# Subnetting Table

**Parent Network:** `192.168.64.0/24`  
**Subnet Mask (Parent):** `255.255.255.0`

The network was subnetted to meet the host requirements for each department and the WAN link between Head Office (HO) and Branch Office (BO).

| Department | Hosts Needed | Subnet Address | Subnet Mask | CIDR | Usable IP Range | Broadcast Address |
|------------|--------------|----------------|-------------|------|----------------|--------------------|
| Sales | 40 | 192.168.64.0 | 255.255.255.192 | /26 | 192.168.64.1 – 192.168.64.62 | 192.168.64.63 |
| IT | 20 | 192.168.64.64 | 255.255.255.224 | /27 | 192.168.64.65 – 192.168.64.94 | 192.168.64.95 |
| Operations | 15 | 192.168.64.96 | 255.255.255.224 | /27 | 192.168.64.97 – 192.168.64.126 | 192.168.64.127 |
| Servers | 14 | 192.168.64.128 | 255.255.255.240 | /28 | 192.168.64.129 – 192.168.64.142 | 192.168.64.143 |
| HR | 10 | 192.168.64.144 | 255.255.255.240 | /28 | 192.168.64.145 – 192.168.64.158 | 192.168.64.159 |
| HO-BO WAN Link | 2 | 192.168.64.160 | 255.255.255.252 | /30 | 192.168.64.161 – 192.168.64.162 | 192.168.64.163 |

## Notes
- The smallest subnet (`/30`) is used for the WAN link between HO and BO routers.
- All subnets are contiguous and derived from `192.168.64.0/24` without overlapping.
- The first usable IP in each subnet is reserved for the default gateway (configured on the HO router for VLANs, and on the HO/BO serial interfaces for the WAN link).
- DHCP server excludes the first 5 IP addresses in each subnet as per Question 4(d).
