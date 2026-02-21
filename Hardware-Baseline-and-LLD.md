# 📖 Hardware Architecture & Low-Level Design (LLD)

This document details the hardware selection for the BeCode Corp project. It explains the purpose, role, and configuration logic for each device in our topology.

---

## 1. Core Router (Cisco ISR 4331)
* **Identifiers:** `R-CORE-01` (Active) and `R-CORE-02` (Warm Spare).
* **What is it?** A Layer 3 (Network) device used to connect distinct networks together.
* **Role in the Project:** It acts as the "Brain" and "Firewall" of our infrastructure. It handles inter-VLAN routing, serves as a DHCP relay, and enforces security policies via Access Control Lists (ACLs) to block unauthorized traffic.
* **Protocols Used:** IPv4 Routing, 802.1Q (VLAN Encapsulation), ICMP (Ping), SSH (Administration), DHCP Relay.
* **Why this choice?** The ISR 4331 is a modern industry standard. Running Cisco IOS-XE, it provides 3 native GigabitEthernet ports, making it perfect for an enterprise backbone.
* **📚 CCNA Modules (NetAcad):**
    * *CCNA 2 - Module 4:* Inter-VLAN Routing (Router-on-a-Stick).
    * *CCNA 3 - Module 4 & 5:* ACL Concepts and Configuration.
* **🛠️ Implementation Tutorial (Configuration Logic):**
    1. Do not assign an IP directly to the physical interface (`Gig0/0/0`). Simply enable it (`no shutdown`).
    2. Create virtual "sub-interfaces" for each VLAN (e.g., `interface Gig0/0/0.10` for Management).
    3. Apply 802.1Q encapsulation (`encapsulation dot1Q 10`) and assign the Gateway IP from our VLSM table (e.g., `192.168.10.33`).
    4. Apply the `ip helper-address 192.168.10.X` command (pointing to the DMZ DHCP Server) on user sub-interfaces to forward DHCP requests.
> **⚠️ Note:** `R-CORE-02` will remain powered off and unpatched. It serves strictly as a "Warm Spare" to demonstrate hardware fault tolerance for the final presentation.

---

## 2. Distribution Switch (Cisco Catalyst 3650-24PS)
* **Identifier:** `SW-CORE`.
* **What is it?** A Multilayer Switch (Layer 3 Switch) capable of both hardware switching (MAC) and routing (IP), providing Power over Ethernet (PoE).
* **Role in the Project:** The central aggregation point. All access switches connect to it. It manages physical redundancy through link aggregation.
* **Protocols Used:** 802.1Q (Trunking), LACP (EtherChannel), STP (Spanning Tree).
* **Why this choice?** A 3650 series switch is robust enough to handle clean LACP (EtherChannel) deployments. 
* **📚 CCNA Modules (NetAcad):**
    * *CCNA 2 - Module 6:* EtherChannel Concepts and Configuration.
* **🛠️ Implementation Tutorial (Configuration Logic):**
    1. Create all VLANs (10, 20, 30, 40, 41, 50, 99, 100) in the local VLAN database.
    2. Group the physically paired ports (e.g., `Gig1/0/2` and `Gig1/0/3`) into a logical `Port-Channel` using LACP.
    3. Configure this `Port-Channel` as an 802.1Q Trunk to allow all VLAN traffic to pass.
> **⚠️ Note:** In Packet Tracer, you must manually insert the `AC-POWER-SUPPLY` module in the "Physical" tab, or the switch will not power on.

---

## 3. Access Switches (Cisco Catalyst 2960-24TT)
* **Identifiers:** `SW-ACC-A` (DMZ), `SW-ACC-B` (Offices), `SW-ACC-C` (Ops).
* **What is it?** Layer 2 switches that connect end devices (PCs, Servers) to the network.
* **Role in the Project:** The security boundary. This is where we block physical intruders and assign specific switch ports to their respective departments.
* **Protocols Used:** 802.1Q (Trunking), LACP (EtherChannel), Port-Security.
* **Why this choice?** The 2960 is the gold standard in CCNA labs for mastering basic switching and port security.
* **📚 CCNA Modules (NetAcad):**
    * *CCNA 2 - Module 3:* VLANs and Trunks.
    * *CCNA 2 - Module 11:* Switch Security (Port-Security).
* **🛠️ Implementation Tutorial (Configuration Logic):**
    1. Configure the EtherChannel facing the `SW-CORE` to match the core's configuration.
    2. Select user ports (e.g., `interface range fastEthernet 0/10 - 20`) and set them to "Access" mode.
    3. Assign them to the correct VLAN (e.g., `switchport access vlan 20` for Study).
    4. Enable Port-Security (`mac-address sticky`) to ensure only one specific PC can use the port.

---

## 4. Application Servers (Generic Server-PT)
* **Identifiers:** `SRV-DNS`, `SRV-DHCP`, `SRV-FTP-AAA`.
* **What is it?** Devices providing Application Layer (OSI Layer 7) services to the entire network.
* **Role in the Project:** Located in the highly secure DMZ (VLAN 100), they automate network addressing (DHCP), resolve domain names (DNS), store files (FTP), and authenticate administrators (AAA/RADIUS).
* **Protocols Used:** IPv4, TCP (FTP), UDP (DNS, DHCP, RADIUS).
* **Why this choice?** Using Packet Tracer's generic servers avoids the complexity of virtualizing full Windows/Linux OSs while perfectly demonstrating Layer 7 competencies.
* **📚 CCNA Modules (NetAcad):**
    * *CCNA 1 - Module 15:* Application Layer (DHCP, DNS, FTP).
    * *CCNA 2 - Module 7:* DHCPv4.
* **🛠️ Implementation Tutorial (Configuration Logic):**
    1. Navigate to **Desktop > IP Configuration**.
    2. Assign a static IP from the DMZ range (e.g., `192.168.10.2`) and the Gateway `192.168.10.1`. *(Without a gateway, they cannot reply to other VLANs!)*.
    3. Navigate to the **Services** tab to enable and configure DHCP (create 7 pools), DNS (create an `A record` for `ftp.becode.corp`), etc.

---

## 5. End-User Hosts (PC-PT & Printer-PT)
* **Identifiers:** `PC-MGMT`, `PC-STUDY`, `PC-PROD`, `PRINTER-MGMT`, etc.
* **What is it?** Simulated employee workstations and peripherals.
* **Role in the Project:** Our "Testers." If `PC-STUDY` can ping `PC-MGMT`, our ACLs are failing. If a PC doesn't receive an IP address, our DHCP relay is broken.
* **Protocols Used:** DHCP (Client), ICMP (Ping), HTTP/FTP (Client).
* **📚 CCNA Modules (NetAcad):**
    * *CCNA 1 - Module 11:* IPv4 Addressing.
* **🛠️ Implementation Tutorial (Configuration Logic):**
    1. **For the Printer:** Assign a static IP in VLAN 10 (Management) so it always remains reachable at the same address.
    2. **For all PCs:** Navigate to **Desktop > IP Configuration** and select **DHCP**. They must dynamically receive their IP, Mask, Gateway, and DNS Server. *(If they get a `169.254.x.x` address, it means APIPA took over due to a network configuration failure).*