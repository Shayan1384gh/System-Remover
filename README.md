<div align="center">

# 💀 System Destroyer

### Educational Malware • Cross-Platform • Security Research

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)
![Version](https://img.shields.io/badge/Version-3.0-red?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge)
![License](https://img.shields.io/badge/License-Educational%20Only-orange?style=for-the-badge)

---

> A Python-based educational malware designed to demonstrate how destructive software operates across different operating systems. For security research and learning purposes only.

</div>

---

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃                  💀 SYSTEM DESTROYER                         ┃
┣━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┫

 ⚠️ DESTRUCTION MODULES

  1 ▸ Delete System Files
  2 ▸ Remove Registry Keys (Windows)
  3 ▸ Destroy Kernel (Linux/macOS)
  4 ▸ Kill Critical Processes
  5 ▸ Destroy Network Connectivity
  6 ▸ Corrupt Filesystem (MBR/GPT)
  7 ▸ Wipe User Data

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  0 ▸ EXIT (System Destroyed)

┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
---

# ⚠️ WARNING

╔═══════════════════════════════════════════════════════════════╗
║                                                               ║
║   🚨 THIS CODE WILL DESTROY YOUR OPERATING SYSTEM! 🚨       ║
║                                                               ║
║   ❌ Delete ALL system files                                  ║
║   ❌ Make your OS UNBOOTABLE                                 ║
║   ❌ Destroy MBR/GPT partition table                         ║
║   ❌ Corrupt the entire filesystem                           ║
║   ❌ Delete ALL user data                                    ║
║   ❌ Break network connectivity                              ║
║   ❌ Kill critical system processes                          ║
║                                                               ║
║   ⚠️  THERE IS NO WAY TO RECOVER! ⚠️                        ║
║                                                               ║
╚═══════════════════════════════════════════════════════════════╝
---

# 🎯 What is This?

This is an educational malware project written in Python that demonstrates how destructive malware works across different operating systems (Windows, Linux, macOS).

Learning Objectives:
- 🔐 System-level programming
- 🖥️ Cross-platform malware behavior
- 🛡️ Security vulnerabilities
- 📁 File system operations
- 🧠 How viruses destroy operating systems

---

# 🛡️ Safety Instructions

## ⚠️ RULES FOR SAFE TESTING

| Rule | Description |
|------|-------------|
| 🖥️ VM Only | Never run on your main system! |
| 📸 Snapshot | Take a VM snapshot before running |
| 🌐 No Network | Disable network in VM |
| 💾 No Important Data | Don't keep important files in VM |
| 📚 Educational Use | Only for learning purposes |

---

# 📦 Requirements

## 1️⃣ Install Python

Download and install Python:

🔗 https://www.python.org/downloads/

Verify installation:

python --version
or

```bash
python3 --version

---

## 2️⃣ Clone Project

bash
git clone https://github.com/yourusername/system-destroyer.git
cd system-destroyer

---

## 3️⃣ Setup Virtual Machine

**Using VirtualBox (Free):**
bash
# Download: https://www.virtualbox.org/
# Create VM with 2GB RAM, 20GB storage
# Install OS and take snapshot

**Using VMware (Free):**
bash
# Download: https://www.vmware.com/products/workstation-player.html
# Create VM with 2GB RAM, 20GB storage
# Install OS and take snapshot

---

## 4️⃣ Run Application

bash
# Windows (Run as Administrator)
python virus.py

# Linux/macOS (Run as Root)
sudo python3 virus.py

# Make executable (Linux/macOS)
chmod +x virus.py
./virus.py
`

---

- Python 3.8+
- os (built-in)
- platform (built-in)
- shutil (built-in)
- subprocess (built-in)
- sys (built-in)
- ctypes (built-in)
- time (built-in)
- random (built-in)

No external libraries needed! All are Python built-ins.

---

# 🎨 Preview

==================================================
    ██████╗ ███████╗███████╗████████╗██████╗
    ██╔══██╗██╔════╝██╔════╝╚══██╔══╝██╔══██╗
    ██║  ██║█████╗  ███████╗   ██║   ██████╔╝
    ██║  ██║██╔══╝  ╚════██║   ██║   ██╔══██╗
    ██████╔╝███████╗███████║   ██║   ██║  ██║
    ╚═════╝ ╚══════╝╚══════╝   ╚═╝   ╚═╝  ╚═╝
        🔥 SYSTEM DESTROYER v3.0 🔥
==================================================

⚠️ SYSTEM DESTROYER ACTIVATED ⚠️
Press Ctrl+C to cancel (5 seconds)...

[+] OS Detected: Linux
[*] Destroying Linux...
██████████████████████████████████████████████ 100%

============================================================
✅ Destroyed 156 files/folders
❌ 3 errors occurred

--- Sample of destroyed items ---
  • File: /boot/vmlinuz
  • File: /etc/passwd
  • Directory: /home/user
  • File: /bin/bash
============================================================

[+] System destruction complete! GOODBYE! 👋
---

# 🔄 Recovery Guide

## Windows Recovery

# Boot from Windows Installation USB
# Select "Repair your computer"
# Open Command Prompt

bootrec /fixmbr
bootrec /fixboot
bootrec /scanos
bootrec /rebuildbcd

# If files are deleted, reinstall Windows
## Linux Recovery

# Boot from Live USB
# Open Terminal

sudo mount /dev/sda1 /mnt
sudo grub-install --root-directory=/mnt /dev/sda
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo chroot /mnt
apt-get install --reinstall linux-image-*
## macOS Recovery

# Boot into Recovery Mode (Cmd+R)
# Open Terminal
# Select "Reinstall macOS" from Recovery Mode
# Or restore from Time Machine backup
---

# ⚠️ Disclaimer

This project is intended for:

- Learning Python
- Security Research
- Understanding Malware
- Educational Purposes
- System Programming

⚠️ ONLY RUN IN VIRTUAL MACHINES!

The author is not responsible for any damage caused by improper usage.
---

# 👨‍💻 Author

### Your Name

📧 Email: your.email@example.com
🐦 Twitter: [@yourhandle](https://twitter.com/yourhandle)
🌐 GitHub: [github.com/yourusername](https://github.com/yourusername)

---

<div align="center">

# ⭐️ Learn • Research • Stay Safe ⭐️

⚠️ REMEMBER: ONLY RUN IN VIRTUAL MACHINE! ⚠️

</div>

# 📚 Requirements
