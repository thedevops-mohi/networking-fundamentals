# Networking Fundamentals – Course Syllabus

This repository contains the complete roadmap for the **Networking Fundamentals** YouTube playlist.  
The course covers foundational theory and hands-on labs using **Cisco Packet Tracer**.  
Each module includes short explanations followed by a practical lab.

Packet Tracer lab files (`.pkt`) will be included in this repository under the **/labs** directory.

---

# 📚 Table of Contents

1. [Module 1 — Introduction to Computer Networking](#module-1--introduction-to-computer-networking)  
   - [What Is a Network?](#1-what-is-a-network)  
   - [OSI & TCP/IP Models](#2-osi-and-tcpip-models)  
   - [Lab 1](#lab-1)

2. [Module 2 — Networking Devices](#module-2--networking-devices)  
   - [Hub](#3-hub)  
   - [Switch](#4-switch)  
   - [Router](#5-router)  
   - [Wireless Access Point](#6-wireless-access-point)  
   - [Labs 2–4](#labs-2-4)

3. [Module 3 — IP Addressing & Subnetting](#module-3--ip-addressing--subnetting)  
   - [IPv4 Addressing](#7-ipv4-addressing)  
   - [Subnetting](#8-subnetting)  
   - [Lab 5](#lab-5)

4. [Module 4 — Routing](#module-4--routing)  
   - [Static Routing](#9-static-routing)  
   - [Dynamic Routing Protocols](#10-dynamic-routing-protocols)  
   - [OSPF](#ospf)  
   - [EIGRP](#eigrp)  
   - [BGP (Beginner Level)](#bgp-beginner-level)  
   - [Labs 6–9](#labs-6-9)

5. [Module 5 — Access Control Lists (ACLs)](#module-5--access-control-lists-acls)  
   - [Standard vs Extended ACLs](#11-access-control-lists-acls)  
   - [Lab 10](#lab-10)

6. [Module 6 — Final Project](#module-6--final-packet-tracer-project)

7. [Labs & Resources](#labs--resources)

8. [Contribution Guidelines](#contribution-guidelines)

---

# Module 1 — Introduction to Computer Networking

## 1. What Is a Network?
A network is a collection of devices that communicate and share resources. Common network types include:
- **LAN** – local networks inside homes and offices  
- **WAN** – long-distance networks such as ISP backbones  
- **Clients & Servers** – user devices and service providers  
- **Enterprise vs Home Networks** – different design and security needs  

---

## 2. OSI and TCP/IP Models
Two standard models that describe how data moves across a network:
- **OSI Model (7 layers):** Helpful for understanding device functions  
- **TCP/IP Model:** Practical model used on the internet  
Examples mapped to layers:
- ARP  
- DNS  
- HTTP/HTTPS  
- ICMP (ping)

---

## Lab 1
- Perform basic pings  
- Inspect ARP tables  
- Inspect MAC address tables  
- Examine routing tables  
- Understand how packets move through the layers  

---

# Module 2 — Networking Devices

## 3. Hub
A simple device that repeats traffic to all connected ports.  
- One collision domain  
- Not secure  
- Slow and outdated  
Used mainly for historical understanding.

---

## 4. Switch
A smarter device that uses **MAC addresses** to forward traffic.  
- Multiple collision domains  
- Supports VLANs  
- Foundation of modern LANs

---

## 5. Router
Routers connect different networks using **IP addresses**.  
- Routes between subnets  
- Can perform NAT, DHCP, and filtering  
- Makes Layer 3 forwarding decisions  

---

## 6. Wireless Access Point
Provides Wi-Fi access for wireless devices.  
Key concepts:
- SSID  
- Wi-Fi channels  
- WPA2/WPA3 security  
- 2.4 GHz vs 5 GHz  

---

## Labs 2–4
- **Lab 2:** Switch connectivity, MAC table, basic VLANs  
- **Lab 3:** Router interface configuration, gateway setup  
- **Lab 4:** WLAN setup, testing wireless connectivity  

---

# Module 3 — IP Addressing & Subnetting

## 7. IPv4 Addressing
Defines logical device identification.  
Topics:
- IP classes  
- Private vs public addresses  
- CIDR  
- Network vs host bits  

---

## 8. Subnetting
Method of dividing networks for security and efficiency.  
Learn:
- Subnet mask calculation  
- Number of host/subnet formulas  
- VLSM  

---

## Lab 5
- Manual IP assignment  
- Designing subnets  
- Testing network segmentation  

---

# Module 4 — Routing

## 9. Static Routing
Routes created manually by administrators.  
- Simple and stable  
- Ideal for small environments  
- Not scalable for bigger networks  

---

## 10. Dynamic Routing Protocols
Routers automatically exchange route information.  
Classes:
- **Distance Vector** – EIGRP  
- **Link State** – OSPF  
- **Path Vector** – BGP  

---

## OSPF
A scalable, enterprise link-state routing protocol.  
- Area-based design  
- Uses cost as metric  
- DR/BDR concept in multi-access networks  

---

## EIGRP
A Cisco-native protocol known for speed and efficiency.  
- DUAL algorithm  
- Load balancing  
- Fast convergence  

---

## BGP (Beginner Level)
Internet-scale routing protocol.  
- Uses AS numbers  
- iBGP and eBGP  
- Peering fundamentals  

---

## Labs 6–9
- **Lab 6:** Static routes + default route  
- **Lab 7:** Basic OSPF configuration  
- **Lab 8:** EIGRP configuration and route verification  
- **Lab 9:** Basic BGP peering and prefix advertisement  

---

# Module 5 — Access Control Lists (ACLs)

## 11. Access Control Lists (ACLs)
Rules used to allow or block specific traffic.  
- **Standard ACL:** Source IP only  
- **Extended ACL:** Source, destination, port, protocol  
- **Implicit Deny:** Traffic not matched is denied  

---

## Lab 10
- Configure Standard ACLs  
- Configure Extended ACLs  
- Apply ACLs to interfaces and VTY  
- Test permitted and denied traffic  

---

# Module 6 — Final Packet Tracer Project

A complete enterprise-style project combining all topics:  
- Multiple VLANs  
- Inter-VLAN routing  
- OSPF/EIGRP  
- ACLs  
- Wireless network  
- Subnet design  
- End-to-end verification  

---

# Labs & Resources

All Packet Tracer labs will be available under:

