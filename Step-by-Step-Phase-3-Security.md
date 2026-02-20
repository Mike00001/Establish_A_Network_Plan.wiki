# 🔴 Phase 3: Services & Security

## 🎯 Objective
To activate the company services (DNS, FTP) and secure the network using a "Zero Trust" approach.

---

## 🖥️ Task 1: DMZ Services
* **Action:** * Configure **DNS:** Map `ftp.becode.corp` to the FTP server IP.
    * Configure **DHCP Pools:** Create one pool for each of the 7 VLANs.
    * Configure **AAA:** Set up a Radius server for router login authentication.
* **📚 CCNA Mapping:**
    * **CCNA 1 (ITN) - Module 15:** Application Layer (DNS/HTTP/FTP).

## 🛡️ Task 2: Network Hardening & ACLs
* **Action:** * **Device Hardening:** Secure SSH access, encrypt passwords (`service password-encryption`).
    * **Port-Security:** Limit each switch port to 1 MAC address (`sticky`).
    * **ACLs (The Firewall):** Create Access Control Lists to:
        * Allow Management to access the Printer.
        * Block Study from reaching the Management VLAN.
        * Isolate Support A from Support B.
* **📚 CCNA Mapping:**
    * **CCNA 2 (SRWE) - Module 11:** Switch Security Configuration.
    * **CCNA 3 (ENSA) - Module 4 & 5:** ACLs for IPv4 Configuration.

---
## ✅ Phase 3 Definition of Done (DoD)
- [ ] PCs can resolve `ftp.becode.corp` via DNS.
- [ ] Unauthorized pings are blocked by ACLs (test the matrix).
- [ ] SSH is only accessible from the IT VLAN.