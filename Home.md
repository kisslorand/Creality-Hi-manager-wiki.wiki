# Creality Hi Manager – Menu Script
&emsp;<img width="348" height="263" alt="image" src="https://github.com/user-attachments/assets/8ace23d9-c24e-4b3e-91b3-39d45e95bc0e" />

## Overview

**Creality Hi Manager** is a menu-based script for the Creality Hi 3D printer that provides a unified interface to install, configure, and manage printer software and system settings. It is designed for advanced users who want fine-grained control over their printer, including managing dependencies, Moonraker, Fluidd, system logging, telemetry, G-code files, and other advanced settings.

The menu script allows the user to:

- Install essential software and dependencies
- Configure printer services
- Enable or disable logging, telemetry, and ADB over network
- Manage stock Creality G-code files
- Control startup self-check routines
- Reboot or exit the menu conveniently

All actions are performed locally on the printer, with clear prompts and safeguards.

---

### Installation

1. Download [`getmanager.py`](https://github.com/kisslorand/Creality-Hi-manager-wiki/releases/download/Manager_downloader/getmanager.py) to your PC.
2. Upload it to the printer, preferably to `/mnt/UDISK`, using SCP or another file transfer method.
3. Run the script on the printer:
```bash
   python3 /mnt/UDISK/getmanager.py
```  
&emsp;&emsp;This will automatically download all supporting scripts (`menu.sh` and accompanying folders) and set the necessary permissions.

---

### Running the Menu Script

After `getmanager.py` finishes type this in you printer:
```bash
/mnt/UDISK/hi-manager/menu.sh
```  
The script will detect the printer model and exit if it is not a Creality Hi F018.

---

## Menu Options

### a) Install dependencies
Installs essential system components and tools via **Entware** and prepares the root user's home directory. This includes:

- `/opt` directory setup and symlinks  
- `opkg` package manager installation  
- Essential packages: `git`, `wget`, `curl`, `jq`, `unzip`  
- SFTP server support  
- Profile updates for PATH  
- Startup scripts for automatic initialization  

The **root home directory** is moved to `/mnt/UDISK/root` to preserve user files across firmware updates.

---

### b) Install Moonraker
Installs or updates **Moonraker**, the backend server for Klipper. The process includes:

- Installing Python virtual environment  
- Cloning/updating the Moonraker repository  
- Installing required Python packages  
- Copying wrapper scripts to `/mnt/UDISK/bin`  
- Replacing legacy Moonraker service with updated mainline version  
- Updating Moonraker configuration and starting the service  

---

### c) Install Fluidd
Installs **Fluidd**, the web interface for Klipper/Moonraker. Features include:

- Downloading and extracting Fluidd to `/mnt/UDISK/fluidd`  
- Updating Nginx configuration to serve Fluidd  
- Registering Fluidd with Moonraker's update manager  
- Restarting Nginx and Moonraker to apply changes  

---

### d) Add Fluidd access on port 80
Updates Nginx configuration to allow Fluidd access via **HTTP port 80** in addition to the default port (4408). This is optional for easier network access without specifying a custom port.

---

### e) Replace/restore motor_control.cfg
Allows replacing the printer's motor control configuration with a **custom version** for advanced tuning. Features:

- Backup of the original motor_control.cfg  
- Optional restoration of the original configuration  
- Warning about potential printer behavior changes  
- Useful for users who want custom axis tuning or calibration  

---

### f) Toggle logging to file
Enables or disables logging to file located in `/mnt/UDISK/creality/userdata/log/log_config.json`.

- Enabled by default 
- The menu option allows users to **disable or enable logging** - whichever if desired  
- Disabling is recommended for users who want to reduce storage wear or avoid large log files  

---

### g) Toggle adbd (ADB over network) service
Enables or disables the **adbd service**. This service allows ADB connections over the network.  

- Enabled by default  
- Disabling can free MCU resources, as most users do not require ADB access  

---

### h) Toggle Creality telemetry services
Allows toggling of telemetry services that communicate with Creality Cloud/Creality Print.  

- Enabled by default  
- Can be disabled to reduce MCU load and background processes  
- Changes require a printer reboot to take effect  

---

### i) Toggle Stock Creality G-code files
Manage stock G-code files that ship with the printer:

- Enable/disable syncing stock G-code files to `/mnt/UDISK/printer_data/gcodes`  
- Comment/uncomment the related Klipper initialization scripts  
- Restore or delete files as needed  
- Useful for advanced users who want to manage their own G-code library  

---

### j) Disable startup self-check process
Disables the printer’s **default hardware and system self-check** performed at power-on or after firmware updates. This includes:

- PID calibration  
- Bed mesh  
- Endstop and hardware verification  

**Note:** This is useful for advanced users who already completed these checks or prefer manual calibration. Skipping the self-check can speed up startup but should only be done if the user is confident in printer readiness.

---

### k) Reboot printer
Immediately reboots the printer.

---

### x) Exit
Exits the menu without performing any actions.


