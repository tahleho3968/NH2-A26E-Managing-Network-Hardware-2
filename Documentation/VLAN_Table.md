# VLAN Table

The following VLANs are configured on **HO-Core** and **HO-Ext** switches to segment departmental traffic at the Head Office.

| VLAN ID | Department Name | Ports Assigned | Subnet | Purpose |
|---------|----------------|----------------|--------|---------|
| 6 | Sales | Fa0/6 – 11 | 192.168.64.0/26 | Sales department workstations |
| 7 | HR | Fa0/12 – 17 | 192.168.64.144/28 | Human Resources department |
| 8 | IT | Fa0/18 – 23 | 192.168.64.64/27 | IT department & Wireless LAN Controller |

## Trunk Links

| Link | Connected Devices | Trunk Ports | Allowed VLANs |
|------|------------------|-------------|----------------|
| HO-Core ↔ HO-Ext | Switch to Switch | Gi0/1 (both ends) | All (6, 7, 8) |
| HO ↔ HO-Core | Router to Switch | HO: Gi0/0/0<br>HO-Core: Gi0/1 | All (6, 7, 8) |

## Notes

- **Unused ports** on HO-Core and HO-Ext are disabled (shutdown) as per Question 2(d).
- Access ports are configured in **access mode** with the appropriate VLAN assigned.
- Trunk links use **802.1Q** encapsulation.
- Inter-VLAN routing is performed on the **HO router** using the router-on-a-stick method (Question 3).
- The Wireless LAN Controller (WLC) is assigned the second usable IP address from the IT VLAN subnet (192.168.64.66) as per Question 4(a).
