# Dual-Stack Network Topology

## 📌 Overview
This project demonstrates a dual-stack (IPv4 + IPv6) network design in Packet Tracer.  
The topology includes multiple LANs connected through two routers (R1 and R2), with R2 linking to an ISP router that provides simulated Internet access.

## 🖧 Topology
- PC1 → LAN 10.0.1.0/24, IPv6 2001:db8:acad:1::/64
- PC2 → LAN 10.0.2.0/24, IPv6 2001:db8:acad:2::/64
- PC3 → LAN 10.0.4.0/24, IPv6 2001:db8:acad:4::/64
- PC4 → LAN 10.0.5.0/24, IPv6 2001:db8:acad:5::/64
- R1 ↔ R2 → 10.0.3.0/24, IPv6 2001:db8:acad:3::/64
- R2 ↔ ISP → 209.165.200.224/30, IPv6 2001:db8:feed:224::/64

## ⚙️ Current Setup
- IPv4 and IPv6 addressing configured
- Routers and PCs connected with default gateways
- ISP router simulates Internet access

## 🚦 Future Work
- Configure **OSPFv2** for IPv4 routing
- Configure **OSPFv3** for IPv6 routing
- Verify neighbor relationships and routing tables
- Add default routes for Internet simulation
