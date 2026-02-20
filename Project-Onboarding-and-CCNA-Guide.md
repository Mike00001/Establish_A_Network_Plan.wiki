# 📘 Project Onboarding & CCNA Study Guide

Welcome to the BeCode Corp Engineering Team! This guide is designed to help you navigate the project while reinforcing your **Cisco CCNA** knowledge. 

Our goal is not just to "make it work," but to build a professional, scalable, and secure infrastructure following industry standards.

---

## 🎓 The CCNA Roadmap
This project is an "All-in-One" application of the three CCNA modules. Below is the mapping of which skills you need for each phase of our deployment.

### 1. Introduction to Networks (CCNA 1 - ITN)
*Used in: Phase 1 (Design) & Phase 3 (Services)*
* **VLSM Subnetting (Module 11):** You must master how to slice a `/24` network to avoid IP wasting.
* **Basic Configuration (Module 2):** Naming devices, securing the console, and configuring management IP addresses.
* **Application Layer (Module 15):** Understanding how DNS, DHCP, and FTP servers interact with clients.

### 2. Switching, Routing, and Wireless Essentials (CCNA 2 - SRWE)
*Used in: Phase 2 (Infrastructure) & Phase 3 (Security)*
* **VLANs & Trunks (Module 3):** Crucial for isolating departments (Support A vs Support B).
* **Inter-VLAN Routing (Module 4):** Configuring the "Router-on-a-Stick" sub-interfaces.
* **EtherChannel (Module 6):** Creating redundant, high-bandwidth links between switches.
* **DHCPv4 (Module 7):** Setting up the DHCP Relay (ip helper-address) to centralize IP distribution.
* **Switch Security (Module 11):** Implementing Port-Security to prevent unauthorized physical access.

### 3. Enterprise Networking, Security, and Automation (CCNA 3 - ENSA)
*Used in: Phase 3 (Security)*
* **ACL Concepts (Module 4 & 5):** Filtering traffic between VLANs (e.g., blocking Study from Management). This is our "Internal Firewall."

---

## 🛠️ Essential Tools
To contribute effectively, make sure you have the following installed and set up:
1. **Cisco Packet Tracer (v8.x):** Our primary simulation environment.
2. **Markdown Editor (e.g., Typora, VS Code):** For updating this Wiki and writing reports.
3. **GitHub Desktop / CLI:** To push your `.pkt` drafts and configuration scripts.

---

## 🤝 Team Working Principles
* **Scripts First:** Never type directly into the Packet Tracer CLI. Write your commands in a text editor first, peer-review them with a teammate, then paste them.
* **Redundancy is Key:** We always assume a cable might fail. Always check if your EtherChannel is operational.
* **Document as you go:** If you change an IP or a VLAN ID, update the VLSM table immediately. A network without documentation is a broken network.

---

## 🔗 Quick Study Links
* [Cisco Networking Academy](https://www.netacad.com/)
* [Packet Tracer Tutorials](https://www.netacad.com/courses/packet-tracer)
* [VLSM Calculator (To verify your math)](https://www.vlsm-calc.net/)

> **Manager's Note:** If you get stuck on a configuration, check the **Step-by-Step** guide in the sidebar. It will tell you exactly which CCNA chapter explains the solution.