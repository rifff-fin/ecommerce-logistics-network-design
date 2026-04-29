# E-Commerce Logistics System - Enterprise Network Design



## 📌 Project Overview

This repository contains a comprehensive enterprise network simulation built using **Cisco Packet Tracer**. The project models the IT infrastructure for an E-Commerce Logistics System, connecting six distinct operational centers across a wide area network (WAN). 



The network ensures full end-to-end connectivity, internal communication, automated IP provisioning, and fault-tolerant routing, adhering to strict enterprise networking rules.



## 🏢 Operational Centers Simulated

1. **MOH** (Main Operations Hub) - 220 devices (DNS & Email Servers)

2. **WHC** (Warehouse Center) - 160 devices (Router-based DHCP)

3. **CSC** (Customer Support Center) - 140 devices (Web, Email, Dedicated DHCP)

4. **DDU** (Delivery Dispatch Unit) - 130 devices (Router-based DHCP)

5. **DPU** (Data Processing Unit) - 90 devices

6. **RPP** (Regional Pickup Point) - 60 devices



## 🛠️ Key Technologies & Protocols Implemented

* **IP Addressing & Subnetting:** Efficient Variable Length Subnet Masking (VLSM) starting from a `1.1.0.0/16` base network.

* **Dynamic Routing:** Configured **RIPv2** for seamless dynamic route exchange between MOH, WHC, DDU, and CSC.

* **Advanced Static Routing:** * Implemented **Floating Static Routes** for automatic failover/backup link activation between WHC and CSC.

    * Configured **Recursive Static Routes** to ensure DPU can reach RPP even during link failures.

* **Route Redistribution:** Successfully redistributed static routes into the RIPv2 domain at the border/main hub router (MOH).

* **Network Services:** Deployed functional central DNS servers, Web Servers (`www.orders.com`), Email Servers (SMTP/POP3), and multiple DHCP topologies.



## 📂 Repository Contents

* `Ecommerce_Network_Simulation.pkt`: The complete, fully functional Cisco Packet Tracer simulation file.

* `Network_Topology.png`: A high-resolution visual diagram of the network architecture.

* `Project_Requirements.pdf`: The original assignment constraints and failure-scenario rules.

* `Network_Documentation.pdf`: Contains the complete VLSM tree, IP addressing tables, router CLI configuration commands, and core design assumptions.



## 🚀 How to Run

1. Download and install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer).

2. Clone or download this repository.

3. Open `Ecommerce_Network_Simulation.pkt` in Packet Tracer.

4. Allow a few seconds for switch ports to turn green and routing tables (RIPv2) to converge. You can use the "Fast Forward Time" button to speed this up.

5. Open the Command Prompt on any PC to test ICMP pings, or open a web browser to navigate to `www.orders.com`.



## 👥 Team & Work Distribution (Group 703)

This project was a collaborative effort. 

* **Abdullah Al Rifat:** Physical Topology & Infrastructure, Basic Services (HTTP, DHCP), Email Services (SMTP/POP3).Advanced Routing (RIPv2, Route Redistribution), Complex Static Routing (Recursive/Floating paths), and End-to-End Testing.

* **Md. Sakib Khan:** IP Planning & Addressing (VLSM calculations), Static Configurations, DNS Server setup.

