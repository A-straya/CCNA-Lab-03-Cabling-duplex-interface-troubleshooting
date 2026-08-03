# CCNA-Lab-03-Trunking
A Cisco CCNA lab demonstrating VLAN trunking between two switches using IEEE 802.1Q.

## Overview

This lab demonstrates how to configure a trunk link between two Cisco switches using the IEEE 802.1Q encapsulation standard. VLAN traffic is carried across the trunk, allowing devices in the same VLAN on different switches to communicate successfully.

---

## Objectives

- Create VLAN 10 and VLAN 20
- Configure access ports
- Configure a trunk link between two switches
- Verify trunk operation
- Test communication across switches

---

## Devices Used

| Device | Quantity |
|---------|---------:|
| Cisco 2960 Switch | 2 |
| PC | 4 |

---

## VLAN Configuration

| VLAN | Name |
|------|------|
| 10 | SALES |
| 20 | IT |

---

## IP Addressing

| Device | VLAN | IP Address |
|---------|------|------------|
| PC1 | 10 | 192.168.10.10/24 |
| PC2 | 10 | 192.168.10.11/24 |
| PC3 | 20 | 192.168.20.10/24 |
| PC4 | 20 | 192.168.20.11/24 |

> Inter-VLAN routing is not configured in this lab.

---

## Configuration

- Create VLANs
- Configure access ports
- Configure trunk ports
- Verify trunk status
- Test end-to-end connectivity

---

## Verification

- `show vlan brief`
- `show interfaces trunk`
- Successful communication between devices in the same VLAN across different switches

---

## Technologies

- Cisco IOS
- IEEE 802.1Q
- VLANs
- Trunking
- Cisco Packet Tracer

---

## Skills Gained

- VLAN management
- Trunk configuration
- Layer 2 switching
- Switch-to-switch communication
- Troubleshooting trunk links

---


##  Outcome

The trunk link successfully carried VLAN 10 and VLAN 20 traffic between both switches, allowing devices in the same VLAN to communicate even when connected to different switches.
