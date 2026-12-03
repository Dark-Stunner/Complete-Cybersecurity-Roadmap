# 🧱 Phase 1: IT Foundations (Months 1–3)

> **Goal:** Build the core IT knowledge that every cybersecurity role depends on.

Most beginners skip this phase and struggle later. **You can't secure what you don't understand.** A SOC analyst reading logs, a pentester exploiting a web app, and a cloud engineer locking down a server all rely on the same foundations: operating systems, networking, and scripting.

Take your time here. Strong fundamentals make everything in the later phases easier.

---

## 🗺️ Phase 1 at a Glance

| # | Area | Why It Matters | Priority |
|---|------|----------------|----------|
| 1️⃣ | Computer & OS Fundamentals | Know what you're defending or attacking | ⭐⭐⭐⭐⭐ |
| 2️⃣ | Networking | Almost every attack and defense happens over a network | ⭐⭐⭐⭐⭐ (most important) |
| 3️⃣ | Programming & Scripting | Automate tasks and understand how tools work | ⭐⭐⭐⭐ |
| 4️⃣ | Home Lab | Practice safely and build proof of your skills | ⭐⭐⭐⭐⭐ |

---

## 1️⃣ Computer & OS Fundamentals

### 🖥️ How Computers Work
Understand what happens under the hood:
- **Hardware:** CPU, RAM, storage, motherboard, network card
- **Memory:** How programs are loaded and run in RAM
- **Processes:** Running programs, and how the OS manages them
- **File systems:** How data is stored and organized (NTFS, ext4, FAT32)
- **Boot process:** What happens from pressing the power button to the login screen

### 🪟 Windows
Most corporate environments run on Windows, so this is essential for defenders.

| Topic | What to Learn |
|-------|---------------|
| **Active Directory (AD)** | Domains, users, groups, and how organizations manage logins centrally |
| **Registry** | A database of system settings (attackers often abuse it for persistence) |
| **Services** | Background programs that start with Windows |
| **Event Logs** | Records of logins, errors, and activity (a key source for investigations) |
| **PowerShell** | Windows' powerful command-line and scripting tool |

### 🐧 Linux
Servers, cloud systems, and most security tools run on Linux. **Aim to live in the terminal.**

| Topic | What to Learn |
|-------|---------------|
| **Command line** | Navigating, searching, and editing files |
| **File permissions** | Read/write/execute, `chmod`, `chown` |
| **Users & groups** | Creating users, `sudo`, root vs. normal users |
| **Package management** | Installing software with `apt`, `yum`, or `dnf` |
| **Services** | Starting and stopping services with `systemctl` |
| **Logs** | Reading system logs in `/var/log` |

**Essential commands to practice:**

```bash
ls  cd  pwd  cat  less  grep  find  chmod  chown
sudo  ps  top  kill  systemctl  journalctl  tail -f
ip a  ping  curl  wget  ssh  scp
```

---

## 2️⃣ Networking (Most Important Foundation)

> 💡 If you only master one thing in Phase 1, make it networking.

### 📐 Core Concepts
- **OSI Model (7 layers) and TCP/IP Model:** How data travels from one device to another
- **IP addressing:** IPv4, IPv6, public vs. private addresses
- **Subnetting:** Splitting networks into smaller parts (CIDR notation like `/24`)
- **MAC address:** A device's physical hardware address
- **ARP:** Maps IP addresses to MAC addresses on a local network

### 🔌 Important Protocols

| Protocol | What It Does |
|----------|--------------|
| **DNS** | Translates domain names (google.com) into IP addresses |
| **DHCP** | Automatically assigns IP addresses to devices |
| **HTTP / HTTPS** | Web traffic (HTTPS is the encrypted version) |
| **FTP** | File transfer (insecure by default) |
| **SSH** | Secure remote access to systems |
| **SMTP** | Sending email |
| **TLS** | Encryption that protects data in transit |

### 🧱 Network Devices and Concepts
- **Routers:** Connect different networks together
- **Switches:** Connect devices within the same network
- **Firewalls:** Filter traffic based on rules
- **VLANs:** Split one physical network into separate logical networks
- **NAT:** Lets many private devices share one public IP
- **VPNs:** Create an encrypted tunnel over the internet

### 🦈 Practice with Wireshark
Wireshark is a free tool that lets you **capture and read network traffic**.

**Beginner exercises:**
- [ ] Capture traffic while visiting a website and find the DNS query
- [ ] Find the TCP three-way handshake (SYN, SYN-ACK, ACK)
- [ ] Compare HTTP and HTTPS traffic and see what's readable
- [ ] Filter by IP, port, and protocol (e.g., `ip.addr == 192.168.1.1`, `dns`, `http`)
- [ ] Follow a TCP stream to see a full conversation

---

## 3️⃣ Programming & Scripting

You don't need to be a software developer, but you **must be able to read and write basic scripts**.

| Language | Priority | Use Case |
|----------|----------|----------|
| 🐍 **Python** | ⭐⭐⭐⭐⭐ | Automation, parsing, simple tools, sockets |
| 🐚 **Bash** | ⭐⭐⭐⭐ | Linux automation |
| 🪟 **PowerShell** | ⭐⭐⭐⭐ | Windows automation and administration |
| 🗄️ **SQL** | ⭐⭐⭐ | Web security, data analysis |
| 🌐 **JavaScript / HTML** | ⭐⭐⭐ | Web security |
| ⚙️ **C / C++ / Assembly** | ⭐⭐ (later) | Reverse engineering, exploit development |

### 🐍 Python: What to Focus On
- Variables, data types, loops, and functions
- Reading and writing files
- Working with lists and dictionaries
- Parsing logs and text (regex basics)
- Making HTTP requests (`requests` library)
- Basic networking with sockets

### 💡 Starter Project Ideas
- A script that counts failed logins from a log file
- A simple port checker
- A password strength checker
- A tool that renames or organizes files automatically
- A script that pulls data from a public API

---

## 4️⃣ Build a Home Lab

A home lab is your **safe playground**. It lets you break things, fix them, and learn without risk. It also gives you projects to show employers.

### 🧰 What You Need
- A computer with **at least 8 GB RAM** (16 GB is better) and about 100 GB of free storage
- Virtualization software: **VirtualBox** (free) or **VMware Workstation Player** (free for personal use)

### 🖥️ Suggested Virtual Machines

| VM | Purpose |
|----|---------|
| **Kali Linux** | Security testing tools |
| **Ubuntu / Debian** | Linux practice and a server to experiment with |
| **Windows 10/11 (evaluation)** | Windows administration, logs, and PowerShell |
| **Windows Server (evaluation)** | Practice Active Directory |
| **pfSense** *(optional)* | Firewall and network segmentation |
| **Splunk Free or Security Onion** *(later)* | Log analysis and monitoring |

### 🔒 Lab Safety Rules
- Use **host-only or internal networks** so lab machines stay isolated from your real network
- **Take snapshots** before making big changes so you can roll back
- Only test on **machines you own or have permission to test**
- Never connect intentionally vulnerable machines directly to the internet

### 🧪 First Lab Projects
- [ ] Install Kali and Ubuntu in VirtualBox
- [ ] Put both VMs on the same internal network and make them ping each other
- [ ] Set up an SSH connection from Kali to Ubuntu
- [ ] Capture the SSH traffic in Wireshark
- [ ] Install a Windows VM and explore Event Viewer
- [ ] Create a Windows domain with Active Directory and add users
- [ ] Host a simple web server on Ubuntu and view its traffic

---

<details>
<summary><b>📚 Recommended Resources for Phase 1 (click to expand)</b></summary>

### 🖥️ OS Fundamentals
- [Linux Journey](https://linuxjourney.com): Free, beginner-friendly Linux lessons
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): Learn Linux commands through a game
- [Microsoft Learn](https://learn.microsoft.com): Free Windows, PowerShell, and AD content
- [TryHackMe: Linux Fundamentals](https://tryhackme.com): Hands-on Linux rooms

### 🌐 Networking
- [Professor Messer](https://www.professormesser.com): Free Network+ and Security+ videos
- [Cisco Networking Academy](https://www.netacad.com): Free intro networking courses
- [Practical Networking (YouTube)](https://www.youtube.com/@PracticalNetworking): Clear networking explanations
- [Wireshark User Guide](https://www.wireshark.org/docs/): Official documentation
- [TryHackMe: Pre Security Path](https://tryhackme.com): Networking and web basics

### 💻 Programming
- [Automate the Boring Stuff with Python](https://automatetheboringstuff.com): Free online book
- [freeCodeCamp](https://www.freecodecamp.org): Python, SQL, JavaScript, and HTML
- [SQLBolt](https://sqlbolt.com): Interactive SQL lessons
- [Bash scripting guides](https://linuxjourney.com): Shell scripting basics

### 🧪 Practice
- [TryHackMe](https://tryhackme.com): Guided labs
- [VirtualBox](https://www.virtualbox.org): Free virtualization
- [Microsoft Evaluation Center](https://www.microsoft.com/evalcenter): Free Windows evaluation ISOs

</details>

---

## 🎓 Optional Certifications

| Cert | Best For |
|------|----------|
| **CompTIA A+** | Complete beginners to IT |
| **CompTIA Network+** | Networking fundamentals |
| **Cisco CCNA** | Deeper, more hands-on networking |

> ⚠️ Certifications are **optional** in this phase. Knowledge and hands-on practice matter more than a certificate. Choose one only if it helps you stay structured.

---

## 📅 Suggested 3-Month Plan

### 📆 Month 1: OS Fundamentals
- [ ] Learn how hardware, memory, processes, and file systems work
- [ ] Install Linux and use the terminal daily
- [ ] Practice file permissions, users, and package management
- [ ] Explore Windows Event Viewer, Registry, and Services
- [ ] Complete Linux and Windows fundamentals rooms on TryHackMe
- [ ] Start the OverTheWire Bandit game

### 📆 Month 2: Networking
- [ ] Learn the OSI and TCP/IP models
- [ ] Practice IP addressing and subnetting daily
- [ ] Study DNS, DHCP, HTTP/HTTPS, SSH, and TLS
- [ ] Learn how routers, switches, firewalls, VLANs, NAT, and VPNs work
- [ ] Capture and analyze traffic with Wireshark
- [ ] Build your home lab

### 📆 Month 3: Scripting and Consolidation
- [ ] Learn Python basics and build 2–3 small projects
- [ ] Learn basic Bash and PowerShell scripts
- [ ] Learn the basics of SQL, HTML, and JavaScript
- [ ] Complete a home lab project and document it on GitHub
- [ ] Review everything and test yourself on the milestone below

---

## ✅ Milestone: Am I Ready for Phase 2?

You are ready when you can:

- [ ] **Explain what happens when you type a URL into a browser** (DNS → TCP → TLS → HTTP)
- [ ] **Write a short Python script** that automates a task
- [ ] Navigate Linux comfortably from the terminal
- [ ] Find important information in Windows Event Logs
- [ ] Explain the OSI model and do basic subnetting
- [ ] Read a Wireshark capture and identify DNS, TCP, and HTTP traffic
- [ ] Run a working home lab with at least 2 virtual machines

### 🧠 Self-Test: What happens when you type `google.com` in a browser?

1. **Browser cache check:** Does the browser already know the IP address?
2. **DNS lookup:** The domain name is resolved to an IP address
3. **TCP connection:** A three-way handshake (SYN, SYN-ACK, ACK) is performed
4. **TLS handshake:** The browser and server agree on encryption and exchange keys
5. **HTTP request:** The browser asks the server for the page
6. **Server response:** The server sends back HTML, CSS, and JavaScript
7. **Rendering:** The browser displays the page

> If you can explain each step in your own words, you've reached the milestone. 🎉

---

## 💡 Tips for Success

1. **Networking first.** If you're short on time, prioritize it above everything else.
2. **Practice, don't just watch.** Passive video watching doesn't build skills.
3. **Use the terminal daily.** Even for simple tasks, it builds muscle memory.
4. **Break things in your lab.** Mistakes teach more than tutorials.
5. **Take notes and document.** Write short blog posts or GitHub write-ups to reinforce learning.
6. **Don't rush.** Three months of solid fundamentals beats rushing into advanced topics.
7. **Stay consistent.** One to two hours daily beats a weekend marathon.

---

## 🗂️ Suggested Folder Structure for Your Repo

```text
Phase-1-IT-Foundations/
├── README.md
├── os-fundamentals/
│   ├── linux-notes.md
│   └── windows-notes.md
├── networking/
│   ├── osi-tcp-ip-notes.md
│   ├── subnetting-practice.md
│   └── wireshark-captures.md
├── scripting/
│   ├── python/
│   ├── bash/
│   └── powershell/
└── home-lab/
    ├── lab-setup.md
    └── lab-diagram.png
```

---

## ➡️ Next Step

Once you've completed Phase 1, move on to **Phase 2**, where you'll start applying these foundations to hands-on security skills.

---

*📝 Note: This is a learning roadmap. Pace yourself, stay curious, and keep your fundamentals strong.*
