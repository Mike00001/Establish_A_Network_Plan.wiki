# 🟢 Phase 1: Design & Architecture foundations

## 🎯 Objective
To build the theoretical and physical blueprint of the BeCode Corp network. We must agree on the "logic" before we touch any CLI.

---

## 📝 Task 1: IP Addressing (VLSM)
We need to divide our `192.168.10.0/24` range into 7 subnets. 

* **Action:** List departments from largest to smallest. Calculate Network ID, Mask, Gateway (.1), and Broadcast for:
    * DMZ (30 IPs), Support A (14 IPs), Support B (14 IPs), Production (14 IPs), Study (14 IPs), Management (6 IPs), IT Dept (6 IPs).
* **📚 CCNA Mapping:** * **CCNA 1 (ITN) - Module 11:** IPv4 Addressing.
    * **CCNA 1 (ITN) - Module 11.10:** Variable Length Subnet Masking (VLSM).

## 🔌 Task 2: Physical Topology & Redundancy
Building the network in Cisco Packet Tracer.

* **Action:** * Place **R-CORE-01** (Active) and **R-CORE-02** (Warm Spare).
    * Place **Switch Core** (3560) and **Access Switches** (2960).
    * **Redundancy:** Connect the Core Switch to Access Switches using **two cables** (preparing for EtherChannel).
    * Place end-devices (PCs, Servers, Printer).
* **📚 CCNA Mapping:**
    * **CCNA 1 (ITN) - Module 4:** Physical Layer.
    * **CCNA 2 (SRWE) - Module 6:** EtherChannel (Introduction).

---
## ✅ Phase 1 Definition of Done (DoD)
- [x] VLSM Table completed and verified.
- [x] Topology drawn in Packet Tracer with all devices labeled.