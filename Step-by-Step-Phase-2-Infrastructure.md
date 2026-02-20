# 🟡 Phase 2: Infrastructure & Routing

## 🎯 Objective
To configure the "plumbing" of the network. We will create the VLANs and ensure data can flow between them.

---

## 🧱 Task 1: Switching (VLANs, Trunks, LACP)
* **Action:** * Create VLANs 10, 20, 30, 40, 41, 50, 100 on all switches.
    * Configure **802.1Q Trunks** between switches (Use VLAN 99 as Native).
    * Configure **EtherChannel (LACP)** on the double-cables to merge them into a single high-speed logical link.
    * Assign access ports to their respective VLANs.
* **📚 CCNA Mapping:**
    * **CCNA 2 (SRWE) - Module 3:** VLANs.
    * **CCNA 2 (SRWE) - Module 6:** EtherChannel Configuration.

## 🛣️ Task 2: Routing & DHCP Relay
* **Action:** * **Router-on-a-Stick:** Create sub-interfaces on the router for each VLAN.
    * **DHCP Relay:** Add `ip helper-address [DHCP_Server_IP]` on every user sub-interface. This allows PCs to get IPs from the DMZ server.
* **📚 CCNA Mapping:**
    * **CCNA 2 (SRWE) - Module 4:** Inter-VLAN Routing.
    * **CCNA 2 (SRWE) - Module 7:** DHCPv4 (Relay section).

---
## ✅ Phase 2 Definition of Done (DoD)
- [ ] `show vlan brief` shows all ports in correct VLANs.
- [ ] `show etherchannel summary` shows status "SU" (Up).
- [ ] All PCs can ping their default gateway.