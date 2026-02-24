# 🛡️ Phase 2.5: Device Hardening (Equipment Security)

## 🎯 1. Mission Objective
The client's requirements state: *"Implement measures like strong passwords and passwords policy, hardened devices and encryption"*. 
Currently, our network devices (`R-CORE-01`, `SW-CORE`, `SW-ACC-A`, `SW-ACC-B`, `SW-ACC-C`) are wide open. Anyone with a console cable can take full control of the BeCode Corp network. Your goal is to lock down administrative access on **all** devices.

## 🔍 2. Pre-flight Checklist (Look Back Before Moving Forward)
*As a network engineer, you must never blindly type commands. Before securing a device, you need to ensure its foundational configuration is ready to support remote access.*

Run a `show running-config` and verify the following items before starting:
* [ ] **Hostname:** SSH cannot be generated on a device named `Router` or `Switch`. Ensure the device has a proper, unique hostname (e.g., `hostname SW-ACC-B`).
* [ ] **Management IP Address:** To test SSH, the device needs an IP. 
  * *For the Router:* Ensure your subinterfaces (e.g., `Gig0/0/0.10`) have their IP addresses.
  * *For the Switches:* Ensure the Management SVI (Switch Virtual Interface, e.g., `interface vlan 10` or `vlan 99`) is created, has an IP address, and is `no shutdown`.
* [ ] **Default Gateway (Switches only):** If you try to SSH into `SW-ACC-B` from a PC in another VLAN, the switch needs to know how to reply back. Ensure `ip default-gateway <Router_IP>` is configured.

## 🧠 3. Why are we doing this? (Theory)
In a production network, physical and remote access is critical. We will implement standard Cisco Best Practices:
1. **Enable Secret:** Protects the privileged EXEC mode with an MD5 hash, unlike the standard `enable password` which is stored in plaintext.
2. **Service Password-Encryption:** Weakly encrypts all other plaintext passwords currently visible in the configuration.
3. **SSH (Secure Shell):** Replaces Telnet. Telnet sends passwords in clear text over the network (easily intercepted with Wireshark). SSH encrypts the entire session.
4. **Banner MOTD:** A legal warning. If an intrusion occurs, not having a banner explicitly forbidding unauthorized access can complicate legal actions.

## 🛠️ 4. The Toolbox (Your turn to code)
Below are the essential Cisco commands you will need. **Note:** *I am not giving you the exact copy-paste script. It is up to you to figure out which configuration mode (Global Config `(config)#` vs Line Config `(config-line)#`) to use for each command.*

### Step A: Basic Passwords & Encryption
You need to secure the privileged mode, secure the physical console port, and encrypt all plaintext passwords in the config file.
* `enable secret <your_password>`
* `password <your_password>` followed by `login` (to apply to the console line)
* `service password-encryption`

### Step B: SSH Configuration (Remote Secure Access)
For SSH to work, a Cisco device requires a hostname, a domain name, and RSA encryption keys. Finally, you must force the virtual lines (VTY) to only accept SSH and use a local database.
* `ip domain-name becode.corp`
* `username admin privilege 15 secret <your_secure_password>`
* `crypto key generate rsa` *(When prompted for the modulus size, type **1024**)*
* Under the VTY lines (`line vty 0 4` or `line vty 0 15`):
    * `transport input ssh`
    * `login local`

### Step C: Legal Warning
Set up a Message of the Day (MOTD). Use a delimiter character (like `#` or `&`) at the beginning and end of your message.
* `banner motd # WARNING: AUTHORIZED ACCESS ONLY. Disconnect immediately. #`
* Don't forget to save your work! (`write memory` or `copy running-config startup-config`)

## 🚀 5. Pro-Tip: Speeding Up with CLI Scripts
Typing the exact same commands manually on 5 different devices is slow and prone to errors. Real network engineers use scripts.
1. Open a simple text editor (Notepad, VSCode, etc.).
2. Write your commands exactly as you would type them in the CLI, line by line.
3. Copy the entire block of text.
4. Go to Packet Tracer, right-click inside the CLI of your target device, and hit **Paste**. The device will execute all lines instantly.
*Warning:* The `crypto key generate rsa` command requires manual input for the key size (1024). It is often best to run your script up to that point, enter the key size manually, and then paste the rest of your script.

## 🧪 6. Validation & QA (Quality Assurance)
Once you have applied your configuration to a device (e.g., `SW-ACC-B`), you **must** test it.
1. Open a PC in the network (e.g., `PC-MGMT`).
2. Go to the Command Prompt.
3. Attempt an SSH connection to the device's management IP. 
   * *Command syntax:* `ssh -l <username> <Target_IP>` (e.g., `ssh -l admin 192.168.10.X`)
4. Enter the password you created.
5. If you reach the device's prompt (e.g., `SW-ACC-B#`), your hardening is **VALIDATED**.