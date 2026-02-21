# 💻 How to Work with CLI Scripts (Team Guide)

To configure the Cisco devices efficiently, we are going to avoid typing commands one by one by hand over and over. Instead, we will use **CLI (Command Line Interface) Scripts**.

### 1. What is a CLI script?
It's simply a text file (made in Notepad, Notepad++, or VSCode) that contains the exact list of commands you would type on the keyboard. When you copy and paste it into the device's console, it executes everything at lightning speed with zero typos.

### 2. How it works and how to use it
The script types the text for you, but the device must be ready to receive it. 

Before pasting your script, you must **ALWAYS** do these two steps manually in the switch/router console:
1. Type `enable` (Enters Privileged EXEC mode, prompt ends with `#`).
2. Type `configure terminal` (Enters Global Configuration mode, prompt ends with `(config)#`).
*Only when you see the `(config)#` prompt should you Right-Click > Paste.*

### 3. How to build a script? 
You don't need to write a perfect 100-line script from a blank page. Here is the professional workflow:

1. **Do it "by hand" first:** Go to *one single* device in Packet Tracer (e.g., `SW-ACC-A`). Type your commands manually, find your errors, and use the `Tab` key for auto-completion. Check if your links turn green.
2. **Extract the configuration:** Go back to Privileged mode (`#`) and type the command `show running-config`.
3. **Copy and Clean:** Select the configuration text that appears, copy it, and paste it into a text editor. Remove the useless system-generated text (like certificates or license info) and keep only the commands you actually typed.
4. **Comment and Reuse:** Add comments using the `!` symbol (e.g., `! --- Trunk Configuration ---`). Boom! You now have a script ready to be slightly modified to configure `SW-ACC-B` and `SW-ACC-C` in just 10 seconds!



### 4. Best Practices
* **Use `!` for comments:** The router/switch ignores any line starting with a `!`. Document your code so others can read it!
* **Test in blocks:** Don't paste a massive script all at once. Paste the "VLAN" block, check for errors. Then paste the "Port-Security" block.
* **Always save (`do write`):** Always put this command at the very end of your script to save your work to the NVRAM. If you don't, everything is lost on reboot.

### 5. 🛠️ Your Starter Template (Copy & Paste)
Here is the basic structure you should use to create your own scripts:

```bash
! ==========================================
! DEVICE : [Device Name]
! ROLE : [What this script does]
! ==========================================

! --- 1. BASIC CONFIGURATION ---
hostname [NAME]
service password-encryption
enable secret cisco123

! --- 2. VLAN CONFIGURATION (Example) ---
vlan 10
 name Management
exit

! --- 3. PORT ASSIGNMENT (Example) ---
interface range FastEthernet0/10 - 24
 switchport mode access
 switchport access vlan 10
exit

! --- SAVE CONFIGURATION ---
do write