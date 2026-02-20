# 📋 TECHNICAL SPECIFICATIONS: "BECODE CORP" PROJECT

**Client:** BeCode Corp.  
**Implementation Team:** Muza, André, Mike  
**Sprint Duration:** 7 Days (Deadline: 01/03/2026 | Presentation: 02/03/2026)  
**Simulation Tool:** Cisco Packet Tracer

---

## 1. Context & Global Architecture
BeCode Corp requires the design of a secure, scalable, and robust Local Area Network (LAN) for its new premises. The chosen architecture is a **centralized hierarchical model** using **Router-on-a-Stick**. A central Core Router will manage inter-VLAN routing and act as the primary **Firewall** through Access Control Lists (ACLs).

## 2. Segmentation & Addressing (VLSM)
The network must be logically segmented to isolate departments and optimize IP address space. **VLSM method is mandatory.**

| VLAN | Department | Capacity |
| :--- | :--- | :--- |
| **10** | Management | 5 Hosts + 1 Network Printer (Bonus) |
| **20** | Study | 8 Hosts |
| **30** | Production | 10 Hosts |
| **40** | Support A | 10 Hosts (Sector 1) |
| **41** | Support B | 10 Hosts (Sector 2) |
| **50** | IT Department | 5 Hosts (Admin Privileges) |
| **100** | DMZ (Servers) | Isolated zone for critical services |
| **99** | Native Management | Technical VLAN for Trunk security (Non-routed) |

## 3. Application Services (Located in DMZ)
All services must be centralized within the DMZ (VLAN 100).
* **DHCP Server:** Dynamically assign IP addresses to all user VLANs (requires `ip helper-address` on the router).
* **DNS Server:** Internal domain name resolution (e.g., `ftp.becode.corp`).
* **FTP Server:** File storage with specific access rights management.
* **AAA Server (Radius):** Centralized authentication for network administrators on Cisco devices.

## 4. Security Policy (Hardening & Firewalling)
Security is the cornerstone of this project. The network must enforce the **"Principle of Least Privilege."**

* **Filtering (ACLs):** Implementation of extended ACLs on the router to strictly control traffic between departments and toward the DMZ, based on a predefined Access Matrix.
* **Device Hardening:**
    * Encrypted passwords (`secret`) and strong password policies.
    * Disable insecure protocols (Telnet disabled, SSHv2 enforced).
    * Disable unused interfaces (`shutdown`).
    * Legal banners implementation (`motd`).
* **Physical Security:** Implement **Port-Security** on access switches to prevent unauthorized devices (`mac-address sticky`).

## 5. Redundancy & High Availability
The network must demonstrate resilience against hardware failures.
* **Physical Redundancy (L2):** Link aggregation (**EtherChannel / LACP**) between the Core Switch and critical Access Switches to ensure bandwidth and continuity.
* **Routing Redundancy (Warm Spare):** A second central router, configured identically, kept offline but ready for manual swap in case of primary hardware failure (Budget vs. Risk justification).

## 6. Additional Peripherals (Nice to Have)
* **Secure Printing Service:** Deployment of a network printer in the Management sector. ACL rules must restrict access (e.g., blocked for the Study sector).

## 7. Expected Deliverables
1. **Simulation File (.pkt):** Clean, functional, visually organized by zones, with all link lights green.
2. **Technical Documentation (PDF):**
    * Network Topology (Logical and Physical).
    * Complete IP Addressing Table (VLSM calculations).
    * Access Control Matrix (Security flows).
    * Key configuration details (Router, EtherChannel, ACLs).
3. **Operational Budget (Nice to Have):** Cost estimation for active hardware (Routers, Switches, Servers).
4. **Oral Presentation (10 min):** Live demonstration of technical choices, security enforcement, and connectivity tests (Ping, DNS resolution, FTP access).