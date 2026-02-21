# 📋 Team Briefing: BeCode Corp Project (Phase 2)

Hi team!

To give you a quick progress update, I have successfully built the "Core" backbone of our network. 

**What has been done so far:**
1. **Physical Cabling:** The full topology is wired according to our LLD.
2. **Router Configuration (`R-CORE-01`):** I configured Inter-VLAN routing (Router-on-a-stick) with our Default Gateways and set up the DHCP relay (`ip helper-address`) to forward all IP requests to the DMZ.
3. **Core Switch Configuration (`SW-CORE`):** I created the VLAN database, enabled EtherChannel (LACP) for redundancy, and set VLAN 99 as the Native VLAN for security.

> ⚠️ **Important Note:** If you open Packet Tracer right now, the Core Switch console will spam `%CDP-4-NATIVE_VLAN_MISMATCH` errors. This is **completely normal**! The network core is just waiting for your access switch configurations to match its parameters to stabilize.

Here are your respective missions to bring our infrastructure to life.

---

## 🎯 Mission for Muza: The Access Layer

Muza, your role is to configure the front line of our network: the access switches (`SW-ACC-A`, `SW-ACC-B`, `SW-ACC-C`).
Currently, these switches are on factory defaults. They don't understand what the Core Switch is trying to tell them, which is creating spanning-tree blocks and mismatch errors.

**What you need to do and why:**

1. **Configure EtherChannel (LACP):**
   * *Why:* Right now, the dual cables connecting to the Core are creating network loops (which are safely blocked by Spanning-Tree, hence the orange dots). You need to bundle these ports so they act as a single, high-speed redundant link.
   * *How:* Use the `channel-group X mode active` command on the GigabitEthernet uplinks (X = 1 for A, 2 for B, 3 for C).
2. **Configure Trunks and the Native VLAN:**
   * *Why:* To fix the current "Mismatch" error, you must tell your switches that the link to the Core is a "Trunk" (a multi-VLAN highway) and that management traffic runs on VLAN 99 (not the default VLAN 1).
3. **Assign VLANs to User Ports:**
   * *Why:* The PCs plugged into the FastEthernet ports don't know which department they belong to.
   * *How:* Create the VLANs on your switches, then assign the `FastEthernet` interfaces to the correct VLAN using `switchport access vlan X`.
4. **Enable Port-Security:**
   * *Why:* To prevent intruders from plugging their own laptops into a corporate wall jack.
   * *How:* Enable security so it remembers the first connected MAC address (`mac-address sticky`) and shuts down the port if a violation occurs.

**📚 Resources to use:**
* The **"Hardware Baseline & LLD"** document on our Wiki (to know which ports to use).
* Your **NetAcad CCNA 2** courses (Module 3 for VLANs/Trunks, Module 6 for EtherChannel, Module 11 for Port Security).
* **MUST READ:** Check out our internal [CLI Script How To Guide](CLI-Script-How-To) to learn the fastest and safest way to deploy your switch configurations.

---

