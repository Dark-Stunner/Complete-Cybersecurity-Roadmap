# 🔐 Phase 2: Security Fundamentals (Months 3 – 6)

> **Goal:** Learn the core concepts, common attacks, and defensive tools that every cybersecurity professional needs, and start practicing them hands-on.

In Phase 1 you learned how systems and networks work. Now you learn **how they get attacked and how they are protected**. This phase is where cybersecurity starts to feel real, so expect to spend a lot of time in labs, not just reading.

---

## 🗺️ Phase 2 at a Glance

| # | Area | What You'll Learn |
|---|------|-------------------|
| 🔑 | Core Concepts | The principles and vocabulary behind all Security work |
| 🌐 | Web Security (OWASP Top 10) | How web applications are attacked and defended |
| 🧪 | Hands-On Practice | Labs and CTFs to build real skills |
| 🏅 | Certification | Security+ as a recognized entry-level credential |

---

## 🔑 1. Core Concepts

### 🧱 Security Principles

| Concept | Simple Explanation | Example |
|---------|--------------------|---------|
| **CIA Triad** | Confidentiality, Integrity, Availability | Encrypt data, verify it hasn't changed, keep systems online |
| **Authentication** | Proving *who you are* | Logging in with a password and a code |
| **Authorization** | Deciding *what you're allowed to do* | A normal user can't open admin settings |
| **Least Privilege** | Give only the minimum access needed | An intern doesn't need access to payroll |
| **Defense in Depth** | Use multiple layers of protection | Firewall + antivirus + MFA + backups |

> 💡 **Authentication vs. Authorization:** Authentication asks "Who are you?" Authorization asks "What can you do?"

---

### 🎭 Threat Actors and Attack Frameworks

**Threat actors** are the people or groups behind attacks:

| Actor | Motivation |
|-------|-----------|
| **Script kiddies** | Curiosity or fun, using ready-made tools |
| **Cybercriminals** | Money (ransomware, fraud, data theft) |
| **Hacktivists** | Political or social causes |
| **Insiders** | Revenge, money, or accidental mistakes |
| **Nation-state groups (APTs)** | Espionage and strategic goals |

**Frameworks that describe how attacks happen:**

- **Cyber Kill Chain:** A 7-step model of an attack: Reconnaissance → Weaponization → Delivery → Exploitation → Installation → Command & Control → Actions on Objectives
- **MITRE ATT&CK:** A large knowledge base of real-world attacker tactics and techniques. Defenders use it to understand and detect attacks, and red teamers use it to plan realistic tests.

> 💡 Spend time browsing the [MITRE ATT&CK matrix](https://attack.mitre.org). You'll see it referenced in almost every security job.

---

### 🔒 Cryptography Basics

You don't need to be a mathematician. You need to understand **what each tool does and when it is used**.

| Concept | What It Does | Example |
|---------|--------------|---------|
| **Symmetric encryption** | One shared key encrypts and decrypts | AES (fast, used for bulk data) |
| **Asymmetric encryption** | Public key encrypts, private key decrypts | RSA, ECC (used for key exchange and identity) |
| **Hashing** | One-way fingerprint of data (can't be reversed) | SHA-256 (verify file integrity, store passwords) |
| **Digital signatures** | Prove who sent something and that it wasn't changed | Signed software updates |
| **PKI** | The system that manages keys and certificates | Certificate authorities (CAs) |
| **Certificates** | Digital IDs that bind a public key to an identity | The padlock 🔒 in your browser |

**Key ideas to remember:**
- Encryption is **reversible** (with the key). Hashing is **not**.
- Passwords should be stored as **salted hashes**, never in plain text.
- HTTPS uses **both** asymmetric encryption (to exchange keys) and symmetric encryption (to encrypt the session).

---

### ⚔️ Common Attacks

| Attack | What It Is | Basic Defense |
|--------|-----------|---------------|
| **Phishing** | Fake emails or messages that trick users into clicking or sharing credentials | Awareness training, email filtering, MFA |
| **Malware** | Malicious software (viruses, trojans, ransomware, spyware) | EDR/antivirus, patching, backups |
| **DoS / DDoS** | Overwhelming a service so legitimate users can't access it | Rate limiting, CDNs, traffic filtering |
| **Man-in-the-Middle (MITM)** | Attacker secretly intercepts communication | HTTPS/TLS, VPNs, certificate validation |
| **Password attacks** | Brute force, dictionary attacks, credential stuffing | Strong/unique passwords, MFA, lockout policies |
| **Social engineering** | Manipulating people instead of systems | Training, verification procedures |

---

### 🩹 Vulnerability Management

| Term | Meaning |
|------|---------|
| **Vulnerability** | A weakness in software, hardware, or configuration |
| **CVE** | A unique ID for a publicly known vulnerability (e.g., `CVE-2021-44228`) |
| **CVSS** | A 0–10 score that rates how severe a vulnerability is |
| **Patching** | Installing updates that fix vulnerabilities |

**The basic cycle:** Discover → Prioritize (using CVSS and business impact) → Patch or mitigate → Verify → Repeat

> 💡 A high CVSS score doesn't always mean high priority. Consider whether the system is exposed to the internet and how important it is.

---

### 🛡️ Security Controls

| Control | What It Does |
|---------|--------------|
| **Firewall** | Filters network traffic based on rules |
| **IDS** | Detects suspicious activity and alerts (monitoring) |
| **IPS** | Detects *and blocks* suspicious activity |
| **Antivirus** | Detects known malware using signatures and behavior |
| **EDR** | Monitors endpoints (laptops, servers) for suspicious behavior and helps respond |
| **SIEM** | Collects logs from everywhere and correlates them to spot threats |
| **WAF** | Protects web applications from attacks like SQL injection and XSS |

Controls are also grouped by purpose: **preventive** (stop it), **detective** (spot it), **corrective** (fix it), and **deterrent** (discourage it).

---

## 🌐 2. Web Security Fundamentals: OWASP Top 10

The **OWASP Top 10** is a list of the most critical web application security risks. It's one of the most important things to learn for AppSec, pentesting, and even SOC roles.

> 📌 The list is updated every few years. Check [owasp.org/Top10](https://owasp.org/Top10/) for the latest edition and study that version.

| Vulnerability | Simple Explanation | Defense |
|---------------|--------------------|---------|
| **Broken Access Control** | Users can access data or actions they shouldn't (e.g., changing an ID in a URL to view someone else's account) | Enforce permissions on the server for every request |
| **SQL Injection** | User input is treated as part of a database query, letting attackers read or change data | Parameterized queries, input validation |
| **Cross-Site Scripting (XSS)** | Malicious scripts run in other users' browsers | Output encoding, Content Security Policy |
| **CSRF** | A logged-in user's browser is tricked into sending an unwanted request | Anti-CSRF tokens, SameSite cookies |
| **SSRF** | The server is tricked into making requests to internal or unintended systems | Allowlists, network segmentation |
| **Insecure Deserialization** | Untrusted data is rebuilt into objects, which can lead to code execution | Avoid deserializing untrusted data, integrity checks |
| **Cryptographic Failures** | Sensitive data is poorly protected or unencrypted | Use strong, modern encryption and TLS |
| **Security Misconfiguration** | Default passwords, open ports, verbose errors | Hardening, regular reviews |
| **Vulnerable & Outdated Components** | Using libraries or software with known flaws | Dependency scanning, patching |
| **Authentication Failures** | Weak login, session, or password handling | MFA, strong session management |
| **Logging & Monitoring Failures** | Attacks go unnoticed | Centralized logging and alerting |

**How to study each one:**
1. Understand **what it is** in simple words
2. See a **real example** (PortSwigger labs are perfect)
3. Learn **how to detect it**
4. Learn **how to prevent it**

> ⚠️ Practice only on intentionally vulnerable labs or systems you own. Never test real websites without written permission.

---

## 🧰 3. Core Tools to Learn

You don't need to master these yet, but you should be comfortable with the basics of each.

| Tool | Used For | Beginner Goal |
|------|----------|---------------|
| **Nmap** | Discovering hosts, open ports, and services | Scan your own lab machines and read the results |
| **Wireshark** | Capturing and analyzing network traffic | Identify DNS, TCP, HTTP, and TLS traffic |
| **Burp Suite (Community)** | Intercepting and testing web traffic | Intercept a request, modify it, and replay it in a lab |

**Starter Nmap commands (only on your own lab or authorized targets):**

```bash
nmap 192.168.56.101              # basic scan
nmap -sV 192.168.56.101          # detect service versions
nmap -p 1-1000 192.168.56.101    # scan a port range
nmap -A 192.168.56.101           # more detailed scan
```

---

## 🧪 4. Hands-On Practice

Reading isn't enough. Skills come from **doing**.

| Platform | What to Do |
|----------|-----------|
| [TryHackMe](https://tryhackme.com/) | Complete the **Complete Beginner**, **Jr Penetration Tester**, and **SOC Level 1** paths |
| [PortSwigger Web Security Academy](https://portswigger.net/web-security) | Free, excellent web security labs |
| [picoCTF](https://picoctf.org/) | Beginner-friendly CTF challenges |

### 📝 Lab Tracker

Keep a log of your progress. It also makes a great portfolio.

| # | Date | Platform | Lab / Challenge | Topic | Done |
|---|------|----------|-----------------|-------|------|
| 1 |  |  |  |  | ⬜ |
| 2 |  |  |  |  | ⬜ |
| 3 |  |  |  |  | ⬜ |

**Target:** Complete **30–50 beginner labs or challenges** by the end of this phase.

### ✍️ Document Your Work
- Write a short walkthrough for each room or lab you complete
- Explain **what you learned**, not just the steps
- **Don't publish flags or direct answers** (this respects the platforms and looks more professional)

---

## 🏅 5. Certification: CompTIA Security+

[![Security+](https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=for-the-badge&logo=comptia&logoColor=white)](https://www.comptia.org/certifications/security)

Security+ is widely recognized and is a common HR filter for entry-level roles.

| Question | Answer |
|----------|--------|
| **Who is it for?** | Beginners and early-career professionals |
| **What does it cover?** | Threats, cryptography, network security, identity management, risk, and incident response |
| **Is it required?** | No, but it opens doors, especially for government and corporate jobs |
| **When to take it?** | After you've covered the concepts above and done hands-on labs |

**Study resources:**
- [Professor Messer](https://www.professormesser.com): Free Security+ video course
- A practice exam set to test yourself before the real exam
- Check the [official exam objectives](https://www.comptia.org/certifications/security) for the current exam version

> 💡 The cert is a **tool**, not the goal. Use it to structure your learning, but make sure you can *apply* the concepts too.

---

## 📅 Suggested 3-Month Plan

### 📆 Month 1: Core Concepts
- [ ] Learn the CIA triad, authentication vs. authorization, least privilege, and defense in depth
- [ ] Study threat actors, the Cyber Kill Chain, and MITRE ATT&CK
- [ ] Learn cryptography basics (symmetric, asymmetric, hashing, signatures, PKI)
- [ ] Start the TryHackMe Complete Beginner path

### 📆 Month 2: Attacks, Defenses, and Web Security
- [ ] Study common attacks and the controls that stop them
- [ ] Learn vulnerability management (CVE, CVSS, patching)
- [ ] Study the OWASP Top 10, one category at a time
- [ ] Complete the PortSwigger labs for SQLi, XSS, and access control
- [ ] Practice with Nmap, Wireshark, and Burp Suite in your home lab

### 📆 Month 3: Practice and Consolidation
- [ ] Continue the TryHackMe Jr Penetration Tester or SOC Level 1 path
- [ ] Try beginner CTFs on picoCTF
- [ ] Reach 30–50 completed labs and challenges
- [ ] Publish walkthroughs on GitHub
- [ ] Review Security+ objectives and take practice exams (if pursuing the cert)

---

## ✅ Milestone: Am I Ready for Phase 3?

You are ready when you can:

- [ ] **Explain the OWASP Top 10 with examples**
- [ ] Use **Nmap, Wireshark, and Burp Suite** at a basic level
- [ ] Explain the difference between symmetric and asymmetric encryption, and between encryption and hashing
- [ ] Describe the Cyber Kill Chain and look up a technique in MITRE ATT&CK
- [ ] Explain what CVE and CVSS are and how patching reduces risk
- [ ] Describe what a firewall, IDS/IPS, EDR, SIEM, and WAF do
- [ ] Have solved **30–50 beginner labs or challenges**
- [ ] Have documented at least a few of them on GitHub

---

## 💡 Tips for Success

1. **Understand, don't memorize.** Ask *why* an attack works and *how* it is stopped.
2. **Learn attack and defense together.** Every vulnerability you learn should come with its fix.
3. **Practice legally.** Only use labs, CTFs, and systems you own or have permission to test.
4. **Write as you learn.** Explaining something in your own words proves you understand it.
5. **Don't chase every tool.** Master Nmap, Wireshark, and Burp Suite basics before adding more.
6. **Be consistent.** One to two hours daily beats long, irregular sessions.
7. **Start thinking about your path.** Notice whether you enjoy attacking (red), investigating (blue), or building (engineering), because Phase 3 is where you specialize.

---

## 🗂️ Suggested Folder Structure for Your Repo

```text
Phase-2-Security-Fundamentals/
├── README.md
├── core-concepts/
│   ├── cia-triad-and-principles.md
│   ├── cryptography-notes.md
│   └── mitre-attack-notes.md
├── web-security/
│   ├── owasp-top-10-notes.md
│   └── portswigger-writeups/
├── tools/
│   ├── nmap-notes.md
│   ├── wireshark-notes.md
│   └── burp-suite-notes.md
├── ctf-and-labs/
│   ├── tryhackme-walkthroughs/
│   ├── picoctf-writeups/
│   └── lab-tracker.md
└── security-plus/
    └── study-notes.md
```

---

## ➡️ Next Step

Once you've completed Phase 2, move on to **Phase 3**, where you choose a specialization and go deeper.

---

*📝 Note: This is a learning roadmap. Practice ethically, stay curious, and keep building on your fundamentals.*
