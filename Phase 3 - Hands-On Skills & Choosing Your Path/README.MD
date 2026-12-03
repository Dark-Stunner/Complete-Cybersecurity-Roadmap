# 🎯 Phase 3: Hands-On Skills & Choosing Your Path (Months 6-12)

> **Goal:** Sample both sides of cybersecurity, commit to a track, build a visible portfolio, and start applying for entry-level roles.

In Phase 0 you explored the landscape, in Phase 1 you built your IT foundations, and in Phase 2 you learned the core security concepts. Now you **get your hands dirty** and decide where you want to specialize.

The plan is simple: **spend about 2 months sampling both Blue Team and Red Team work, then commit to a track.** You don't need to be sure from day one. Real experience shows you what you enjoy.

---

## 🗺️ Phase 3 at a Glance

| # | Step | What You'll Do |
|---|------|----------------|
| 🔵 | Blue Team Sampling | Investigate alerts, read logs, use a SIEM |
| 🔴 | Red Team Sampling | Practice the attack lifecycle in legal labs |
| 🧭 | Choose Your Track | Pick Offensive, Defensive, or GRC |
| 📝 | Document Everything | Build your portfolio |
| 🏅 | Entry Certs by Track | Choose a certification that matches your track |
| 💼 | Start Applying | Target entry-level roles |

---

## ⏱️ Suggested Timeline (Months 6-12)

| Period | Focus |
|--------|-------|
| **Months 6-7** | Blue Team sampling (about 1 month) and Red Team sampling (about 1 month) |
| **Month 8** | Reflect, choose your track, plan your path |
| **Months 8-11** | Go deeper in your track, build portfolio projects, study for a cert |
| **Months 11-12** | Polish your portfolio and resume, apply for roles |

> 💡 These timelines are flexible. If you need more time, take it. The goal is real skill, not speed.

---

## 🔵 1. Blue Team Sampling

**The idea:** Experience what it feels like to be a defender: watching for attacks, investigating alerts, and deciding what's real.

### 📜 Read Logs and Investigate Alerts
The core skill of defensive work is answering: **"What happened, and is it malicious?"**

For every alert or log entry, practice asking:
- **Who** was involved (user, host, IP)?
- **What** happened (login, file change, process started)?
- **When** did it happen, and what happened before and after?
- **Is it normal** for this user or system?

### 🔍 Use a SIEM
A **SIEM** collects logs from many systems and helps you search and detect suspicious activity.

| Tool | Notes |
|------|-------|
| **Splunk Free** | Industry-standard search and analysis, great for learning |
| **Elastic / Wazuh** | Open-source stack for log analysis and endpoint monitoring |
| **Security Onion** | A free all-in-one platform for network monitoring and detection |

**Beginner goals:**
- [ ] Install one SIEM in your home lab
- [ ] Send logs from a Windows or Linux VM into it
- [ ] Search for failed logins and build a simple dashboard
- [ ] Create a basic alert (e.g., multiple failed logins from one IP)

### 🧰 Key Defensive Tools and Concepts

| Tool / Concept | What It Is |
|----------------|------------|
| **Sysmon** | A Windows tool that records detailed activity (process creation, network connections, file changes) |
| **Windows Event IDs** | Numbered log events that tell you what happened (see the table below) |
| **Snort / Suricata** | Network intrusion detection systems that inspect traffic using rules |
| **YARA** | Rules for identifying and classifying malware by patterns |
| **Sigma** | A generic format for writing detection rules that work across different SIEMs |

**Useful Windows Event IDs to know:**

| Event ID | Meaning |
|----------|---------|
| **4624** | Successful logon |
| **4625** | Failed logon |
| **4672** | Special privileges assigned (admin-level logon) |
| **4688** | A new process was created |
| **4720** | A user account was created |
| **7045** | A new service was installed |

### 🏋️ Practice Platforms

| Platform | What It Offers |
|----------|----------------|
| [LetsDefend](https://letsdefend.io) | Simulated SOC alerts and investigations |
| [Blue Team Labs Online](https://blueteamlabs.online) | Defensive challenges and investigations |
| [CyberDefenders](https://cyberdefenders.org) | Blue team CTFs and forensics challenges |
| [TryHackMe SOC Level 1](https://tryhackme.com) | Guided SOC analyst path |

---

## 🔴 2. Red Team Sampling

**The idea:** Learn how attackers think, so you understand what defenders are up against. **Everything here is done only in legal labs or on systems you have written permission to test.**

### 🔁 The Attack Lifecycle

| Stage | What It Means |
|-------|---------------|
| **1. Recon** | Gathering information about the target |
| **2. Scanning** | Finding live hosts, open ports, and services |
| **3. Exploitation** | Taking advantage of a weakness to gain access |
| **4. Privilege Escalation (PrivEsc)** | Going from a low-privilege account to a higher one |
| **5. Post-exploitation** | What you do after access: explore, move laterally, collect evidence |

> 💡 Map each stage to **MITRE ATT&CK** from Phase 2. It shows you the defender's view of the same steps.

### 🧰 Tools to Learn

| Tool | Used For |
|------|----------|
| **Nmap** | Port and service scanning |
| **Burp Suite** | Testing and intercepting web traffic |
| **Metasploit** | A framework for organizing and running known exploits in labs |
| **Gobuster** | Discovering hidden directories and files on web servers |
| **John the Ripper / Hashcat** | Cracking password hashes (in labs) |
| **BloodHound** *(later)* | Mapping attack paths in Active Directory |

### 🏋️ Practice Platforms

| Platform | What to Do |
|----------|-----------|
| [Hack The Box](https://www.hackthebox.com) | Start with **Starting Point** and **easy machines** |
| [TryHackMe](https://tryhackme.com) | Offensive paths and guided rooms |
| [PortSwigger Academy](https://portswigger.net/web-security) | Keep sharpening web skills |

### ⚖️ Ethics Reminder
- Only test systems you **own** or have **written permission** to test
- Stay within the **scope** and rules of every lab and platform
- Never use these skills on real targets without authorization. It is illegal and ends careers.

### 🧠 How to Approach a Machine
1. Scan and enumerate **thoroughly** before trying anything
2. Take notes as you go
3. Try for a while before looking for hints (struggling is how you learn)
4. After solving it, **write up** what you did and why it worked
5. Read other people's write-ups to learn different approaches

---

## 🧭 3. Choosing Your Track

After sampling both sides, reflect honestly.

| Question | Points Toward |
|----------|--------------|
| Did investigating alerts and logs feel satisfying? | 🔵 Defensive |
| Did you enjoy breaking into labs and solving puzzles? | 🔴 Offensive |
| Do you prefer policies, risk, audits, and communication? | 📋 GRC |
| Do you enjoy building and automating more than investigating? | ☁️ Engineering (revisit Phase 0) |

**Reflection prompts:**
- Which labs did I lose track of time on?
- Which tasks felt like work I'd do every day?
- Which roles match the jobs I see on LinkedIn that interest me?

> 💡 **Your choice isn't permanent.** Many professionals start in one area (like SOC) and move to another (like pentesting or detection engineering). Pick the track that fits you *now*.

---

## 📝 4. Document Everything

This is what separates you from other beginners. **Your portfolio is proof that you can do the work.**

### 📚 What to Publish
- **Write-ups** of machines and labs you've solved
- **Lab setup guides** (e.g., "How I built a SIEM in my home lab")
- **Small scripts and tools** you've written
- **Detection rules** (Sigma, YARA, Snort/Suricata) you've created
- **Reflections** on what you learned

### 🛠️ Where to Publish

| Option | Best For |
|--------|----------|
| **GitHub** | Code, scripts, rules, structured write-ups |
| **Blog (Medium, Hashnode, personal site)** | Longer explanations and storytelling |
| **Notion** | Organized notes and public pages |
| **LinkedIn** | Sharing highlights and building your network |

### ✅ Good Write-Up Checklist
- [ ] Clear goal: what was the lab or challenge?
- [ ] Step-by-step approach, with your reasoning
- [ ] Screenshots or command output (hide sensitive info)
- [ ] What you learned and what you'd do differently
- [ ] Defensive takeaways (how this would be detected or prevented)
- [ ] **No flags or direct answers** for active challenges

### 💼 Portfolio Project Ideas

| Track | Project Ideas |
|-------|---------------|
| 🔵 **Defensive** | Build a SIEM lab with dashboards and alerts; write Sigma rules; complete 10 SOC investigations and document them |
| 🔴 **Offensive** | Publish 10-15 machine write-ups; document a full lab attack chain; build a small recon script |
| 📋 **GRC** | Write a sample risk assessment; map controls to ISO 27001; draft a security policy and an audit checklist |

---

## 🏅 5. Entry Certs by Track

Choose **one** cert that matches your track. Don't collect them all.

| Track | Certifications |
|-------|----------------|
| 🔴 **Offensive** | **eJPT** → **PNPT** or **CPTS** |
| 🔵 **Defensive** | **BTL1**, **CompTIA CySA+** |
| 📋 **GRC** | **ISC2 CC**, **ISO 27001 Foundation** |

### 📖 Quick Guide

| Cert | Who It's For | Notes |
|------|--------------|-------|
| **eJPT** | Beginner pentesters | Practical, hands-on entry-level exam |
| **PNPT** | Aspiring pentesters | Practical exam that simulates a real engagement, including Active Directory |
| **CPTS** | Aspiring pentesters | Deep, hands-on path from Hack The Box |
| **BTL1** | Aspiring SOC and DFIR analysts | Practical blue team exam |
| **CompTIA CySA+** | Security analysts | Detection, analysis, and response concepts |
| **ISC2 CC** | Complete beginners, GRC | Entry-level cert covering security basics |
| **ISO 27001 Foundation** | GRC and audit | Introduces the ISO 27001 standard |

> ⚠️ Certification details, pricing, and exam formats change. **Always check the official provider's site** before you commit.

> 💡 Certs help you get past filters, but **portfolio + skills + communication** win interviews.

---

## 💼 6. Applying for Entry-Level Roles

### 🎯 Target Roles

| Role | Track | What You'd Do |
|------|-------|---------------|
| **SOC Analyst (L1)** | 🔵 Defensive | Monitor alerts, triage incidents, escalate threats |
| **Junior Pentester** | 🔴 Offensive | Assist with security tests and write reports |
| **Security Analyst** | 🔵 General | Monitor, investigate, and improve security posture |
| **Vulnerability Analyst** | 🔵 / 🔴 | Scan systems, prioritize vulnerabilities, track fixes |
| **IT Auditor** | 📋 GRC | Evaluate controls and check compliance |

### 📄 Application Checklist
- [ ] Resume focused on **projects, labs, and skills**
- [ ] GitHub or blog portfolio linked clearly
- [ ] LinkedIn profile updated, with a clear headline and summary
- [ ] A short "tell me about yourself" pitch practiced aloud
- [ ] Ability to explain **any** write-up you've published in detail
- [ ] A list of target companies and roles tracked in a spreadsheet

### 🌱 Alternative Entry Routes
Many people start in **IT support or help desk**, **network administration**, or **system administration**, then move into security. Your Phase 1 foundations make you a strong candidate for these roles, and they are valid stepping stones.

> 💡 Don't wait until you feel 100% ready. **Apply while you keep learning.**

---

## 📅 Suggested Plan for Months 6-12

### 📆 Months 6-7: Sample Both Sides
- [ ] Set up a SIEM and investigate sample logs
- [ ] Complete several LetsDefend, BTLO, or CyberDefenders challenges
- [ ] Learn key Windows Event IDs and basic Sysmon
- [ ] Solve Hack The Box Starting Point and easy machines
- [ ] Practice the Recon → PrivEsc lifecycle with Nmap, Gobuster, Burp Suite, and Metasploit
- [ ] Write up at least 5 labs from each side

### 📆 Month 8: Decide
- [ ] Reflect on what you enjoyed most
- [ ] Review job postings for your chosen track
- [ ] Choose your track and write down your 6-month plan

### 📆 Months 8-11: Go Deeper
- [ ] Follow a structured path for your track
- [ ] Study for your entry cert
- [ ] Build 2-3 strong portfolio projects
- [ ] Publish regularly on GitHub, your blog, or LinkedIn

### 📆 Months 11-12: Launch
- [ ] Polish your resume, GitHub, and LinkedIn
- [ ] Apply for entry-level roles
- [ ] Practice technical and behavioral interview questions
- [ ] Network with professionals and attend meetups or online events

---

## ✅ Milestone: Am I Ready to Move Forward?

You are ready when you have:

- [ ] **Chosen a track** (Offensive, Defensive, or GRC)
- [ ] **Built a visible portfolio** (GitHub, blog, or Notion) with write-ups, lab setups, and scripts
- [ ] Completed hands-on labs from **both** sides before choosing
- [ ] Started working toward (or earned) an **entry cert** for your track
- [ ] **Started applying** for entry-level roles such as SOC Analyst L1, Junior Pentester, Security Analyst, Vulnerability Analyst, or IT Auditor

---

## 💡 Tips for Success

1. **Sample before you commit.** Real experience beats guesswork.
2. **Document as you go.** Don't leave write-ups for later.
3. **Quality over quantity.** A few detailed projects beat dozens of shallow ones.
4. **Think like both sides.** Attackers who understand detection and defenders who understand attacks are the strongest.
5. **Network.** Join Discord communities, attend local meetups, and talk to people in the field.
6. **Stay ethical.** Reputation matters in this industry.
7. **Handle rejection well.** Entry-level hiring is competitive, so keep improving and keep applying.
8. **Rest.** Burnout is real, so keep a steady pace.

---

## 🗂️ Suggested Folder Structure for Your Repo

```text
Phase-3-Hands-On-Skills/
├── README.md
├── blue-team/
│   ├── siem-lab-setup.md
│   ├── sysmon-and-event-ids.md
│   ├── detection-rules/
│   │   ├── sigma/
│   │   └── yara/
│   └── investigations/
├── red-team/
│   ├── attack-lifecycle-notes.md
│   ├── hackthebox-writeups/
│   ├── tryhackme-writeups/
│   └── scripts/
├── grc/
│   ├── risk-assessment-sample.md
│   └── iso27001-control-mapping.md
├── portfolio/
│   ├── resume.md
│   └── project-index.md
└── certifications/
    └── study-notes.md
```

---

## ➡️ What Comes Next

Once you've chosen your track and started applying, continue deepening your skills: more advanced labs, a stronger cert, real-world projects, and specialization. Keep learning, because the field changes constantly.

---

*📝 Note: This is a learning roadmap. Your path may look different from this one, and that's completely fine. Stay curious, stay ethical, and keep building.*
