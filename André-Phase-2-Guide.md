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

## 🎯 Mission for André: DMZ Services

André, your role is to configure the software "brain" of the company: the servers located in the highly secure DMZ (VLAN 100).
Currently, the company's PCs have no IP addresses. They are completely blind. Your goal is to automate network addressing and name resolution.

> *Note: Unlike Muza, your work will mostly be done via the Packet Tracer Graphical User Interface (GUI), specifically in the "Desktop" and "Services" tabs of the servers.*



**What you need to do and why:**

1. **Address the Servers (Static IPs):**
   * *Why:* A server must always remain at the exact same address so clients can easily find it.
   * *How:* Go to `SRV-DNS`, `SRV-DHCP`, and `SRV-FTP-AAA`. Give them a static IP, a subnet mask, and **most importantly, the Default Gateway** (the Router's IP for VLAN 100). Without a Gateway, they cannot reply to other departments!
2. **Configure the DHCP Server (`SRV-DHCP`):**
   * *Why:* This server will automatically distribute IPs to every PC in the company.
   * *How:* Go to the Services > DHCP tab. You must create a different "Pool" for each VLAN (Management, Study, Prod, etc.). For each pool, enter the Default Gateway (the router's sub-interface IP for that specific subnet) and the IP of your DNS server.
3. **Configure the DNS Server (`SRV-DNS`):**
   * *Why:* So employees can simply type `ftp.becode.corp` instead of memorizing complex IP addresses.
   * *How:* Go to Services > DNS. Create an "A Record" for `ftp.becode.corp` pointing to the IP of your FTP server.

**📚 Resources to use:**
* Our **VLSM Table** on the Wiki (essential for knowing the IPs, masks, and Gateways of each department).
* Your **NetAcad CCNA 1** (Module 11 for IPv4 addressing) and **CCNA 2** (Module 7 for DHCP).
* **Good to know:** Even though you'll mostly use the GUI, take a look at our [CLI Script How To Guide](CLI-Script-How-To) to understand how the rest of the team deploys configurations.

***
