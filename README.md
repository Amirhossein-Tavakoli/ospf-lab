# Multi-Area OSPF Lab

> **Author:** Amirhossein Tavakoli  
> **Tool:** Cisco Packet Tracer  
> **Level:** Intermediate

---

## 📋 Overview

This lab demonstrates the implementation of a Multi-Area OSPF network based on a hierarchical design. The topology consists of a Backbone Area (Area 0) connected to Area 1 and Area 2 through Area Border Routers (ABRs). The lab focuses on scalable routing, route exchange between areas, and end-to-end connectivity.

---

## 🖧 Topology

![Topology](topology.png)

---

## 🎯 Objectives

- Configure Multi-Area OSPF
- Configure Backbone Area (Area 0)
- Configure Area 1 and Area 2
- Configure Area Border Routers (ABRs)
- Advertise all connected networks
- Verify routing tables and OSPF neighbors
- Test end-to-end connectivity

---

## 🔧 Devices Used

| Device | Model | Role |
|--------|-------|------|
| R1 | Cisco 2811 | Backbone Router |
| R2 | Cisco 2811 | ABR (Area 0 / Area 1) |
| R3 | Cisco 2811 | ABR (Area 0 / Area 2) |
| R4 | Cisco 2811 | Internal Router (Area 1) |
| R5 | Cisco 2811 | Internal Router (Area 1) |
| R6 | Cisco 2811 | Internal Router (Area 2) |
| R7 | Cisco 2811 | Internal Router (Area 2) |
| Switch0-5 | Cisco 2960 | Layer 2 Switches |
| PC1-PC4 | PC-PT | End Devices |

---

## ⚙️ Key Configurations

### OSPF Configuration (ABR Example)

```bash
Router(config)# router ospf 1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
Router(config-router)# network 192.168.24.0 0.0.0.255 area 1
Router(config-router)# network 192.168.25.0 0.0.0.255 area 1
```

### Internal Router Example

```bash
Router(config)# router ospf 1
Router(config-router)# network 192.168.4.0 0.0.0.255 area 1
Router(config-router)# network 192.168.24.0 0.0.0.255 area 1
```

---

## ✅ Verification Commands

```bash
Router# show ip ospf neighbor
Router# show ip route
Router# show ip ospf database
Router# show ip protocols
Router# ping <destination-ip>
```

---

## 🌐 Network Addressing

| Network | Area |
|---------|------|
| 192.168.1.0/24 | Area 0 |
| 192.168.24.0/24 | Area 1 |
| 192.168.25.0/24 | Area 1 |
| 192.168.4.0/24 | Area 1 |
| 192.168.5.0/24 | Area 1 |
| 192.168.36.0/24 | Area 2 |
| 192.168.37.0/24 | Area 2 |
| 192.168.6.0/24 | Area 2 |
| 192.168.7.0/24 | Area 2 |

---

## 📁 Files

| File | Description |
|------|-------------|
| `ospf-lab.pkt` | Cisco Packet Tracer project |
| `topology.png` | Network topology |

---

## 📚 Concepts Covered

- OSPF Multi-Area
- Backbone Area (Area 0)
- Area Border Router (ABR)
- Link-State Routing
- OSPF Neighbor Adjacency
- Route Propagation
- Hierarchical Network Design
