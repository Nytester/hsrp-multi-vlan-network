# Highly Available Multi-VLAN Enterprise Network (HSRP)

## 📌 Project Overview
This project demonstrates the design and implementation of a highly available enterprise LAN using Cisco Packet Tracer. The network uses VLAN segmentation, inter-VLAN routing via router-on-a-stick, and HSRP to provide redundant default gateways and ensure uninterrupted connectivity during router failure.

## 🛠️ Technologies Used
- Cisco Packet Tracer
- VLANs (802.1Q)
- Router-on-a-Stick
- HSRP (First-Hop Redundancy Protocol)
- Inter-VLAN Routing
- Static IP Addressing

## 🗂️ Network Design
- VLAN 10 (HR): 192.168.10.0/24
- VLAN 20 (IT): 192.168.20.0/24
- VLAN 30 (Sales): 192.168.30.0/24
- HSRP Virtual Gateways:
  - 192.168.10.1
  - 192.168.20.1
  - 192.168.30.1

## 🔁 High Availability
R1 is configured as the active gateway and R2 as the standby gateway using HSRP. During a simulated failure of R1, R2 automatically takes over the gateway role, maintaining uninterrupted connectivity for all VLANs.

## ✅ Verification
- VLAN configuration verified using `show vlan brief`
- Trunking verified using `show interfaces trunk`
- HSRP state verified using `show standby`
- Inter-VLAN communication tested using ICMP ping

## 📂 Files Included
- Packet Tracer topology (.pkt)
- Device configuration files
- Screenshots for verification
