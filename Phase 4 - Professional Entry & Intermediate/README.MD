# 💼 Phase 4: Professional Entry & Intermediate (Year 1–2)

> **Goal:** Get your first cybersecurity or IT job, gain paid experience, and go deep into one specialization.

Phases 0-3 built your knowledge, skills, and portfolio. Phase 4 is where you **turn that into a career**. **Paid experience beats solo study.** Working on real systems, real incidents, and real teams teaches things no lab can.

---

## 🗺️ Phase 4 at a Glance

| # | Step | What You'll Do |
|---|------|----------------|
| 💼 | Get Your First Role | SOC, helpdesk/sysadmin, internship, or junior security job |
| 🧭 | Choose a Deep-Dive Track | Pick one of five specialization tracks |
| 🏅 | Intermediate Certs | Validate your skills with a recognized cert |
| 📈 | Skill Progression | Grow from junior to intermediate over 1-2 years |

---

## 💼 1. Get a Job

### 🚪 Common Entry Points

| Entry Point | Why It Works |
|-------------|--------------|
| **SOC Analyst (L1)** | The most common direct entry into security |
| **Helpdesk / Sysadmin → Security** | You learn real systems, users, and troubleshooting, then move over |
| **Network Administrator → Security** | Strong networking is valuable for almost every track |
| **Internship / Apprenticeship** | Structured learning with mentors |
| **Junior Security / Vulnerability Analyst** | Hands-on security work early on |

> 💡 **Many strong specialists started in IT support or networking.** A helpdesk job is not a detour. It is a legitimate path and builds skills many security people lack.

### 📄 Job Search Checklist
- [ ] Resume focused on **projects, labs, and measurable results**
- [ ] Portfolio (GitHub, blog) linked clearly at the top
- [ ] LinkedIn updated with a clear headline and summary
- [ ] A tracker for applications, contacts, and follow-ups
- [ ] Practice for technical and behavioral interviews
- [ ] Networking: meetups, Discord communities, LinkedIn conversations

### 🎤 Interview Preparation
- Be able to explain **every project and write-up** on your resume in detail
- Practice explaining concepts simply (e.g., "What happens when you type a URL into a browser?")
- Prepare scenario answers: *"An alert fires for multiple failed logins. What do you do?"*
- Prepare questions to ask the interviewer about the team, tools, and growth

> 💡 Don't wait until you feel 100% ready. Apply while you keep learning, and treat every rejection as feedback.

---

## 🧭 2. Choose Your Deep-Dive Track

Pick **one** track to go deep in. Your first job may influence this choice, and you can change later. Many professionals do.

| Track | Best If You Enjoy... |
|-------|----------------------|
| 🔴 **A. Penetration Testing / Red Team** | Breaking in, puzzles, and thinking like an attacker |
| 🔵 **B. SOC / IR / Threat Hunting** | Investigating, detective work, and responding to incidents |
| ☁️ **C. Cloud Security** | Modern infrastructure, automation, and architecture |
| 💻 **D. AppSec / DevSecOps** | Code, development pipelines, and building secure software |
| 📋 **E. GRC** | Policies, risk, audits, and communication |

---

### 🔴 A. Penetration Testing / Red Team

**What you'll focus on:**

| Skill Area | Concepts |
|------------|----------|
| **Advanced web app testing** | Business logic flaws, API testing, authentication bypasses |
| **Active Directory attacks** | Kerberoasting, pass-the-hash, lateral movement, domain escalation (learn how they work and how they are detected) |
| **Network & wireless pentesting** | Internal and external network assessments, Wi-Fi security |
| **Mobile app testing** | Android and iOS application security |
| **Reporting** | Clear, actionable reports for technical and non-technical readers |

> 💡 **A pentest is only as useful as its report.** Findings need clear impact, evidence, and fix recommendations. Strong writing sets you apart.

**Certifications:** `OSCP` (industry benchmark) → `CRTO`, `OSWE`, `OSEP`

**Practice ideas:**
- Complete a structured Active Directory lab and document the full attack chain
- Practice writing a sample pentest report from a lab you solved
- For every technique you learn, also note **how defenders would detect it**

> ⚠️ Practice only in legal labs or with written authorization.

---

### 🔵 B. SOC / Incident Response / Threat Hunting

**What you'll focus on:**

| Skill Area | Concepts |
|------------|----------|
| **Detection engineering** | Writing SIEM queries and detection rules, reducing false positives |
| **Incident response lifecycle (NIST)** | Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity |
| **Forensics** | Memory analysis (Volatility) and disk analysis (Autopsy) |
| **Threat hunting** | Proactively searching using hypotheses and MITRE ATT&CK |
| **Malware triage** | Quickly assessing suspicious files and behavior |
| **EDR tools** | CrowdStrike, Microsoft Defender, SentinelOne |

**Certifications:** `CySA+`, `GCIH`, `GCFA`, `BTL2`, `GCIA`

**Practice ideas:**
- Write detection rules for techniques from MITRE ATT&CK and test them in your lab
- Analyze a memory image and a disk image, then document your findings
- Run a threat hunt: *"Hypothesis: an attacker is using scheduled tasks for persistence. What logs would show it?"*
- Write a sample incident report with a timeline

---

### ☁️ C. Cloud Security

**What you'll focus on:**

| Skill Area | Concepts |
|------------|----------|
| **One cloud first** | Master **AWS, Azure, or GCP** before touching the others |
| **Core cloud security** | IAM, networking, logging, storage security |
| **Infrastructure as Code** | Terraform and securing IaC templates |
| **Containers & Kubernetes** | Container image security, cluster hardening |
| **CSPM tools** | Cloud Security Posture Management: finding misconfigurations |
| **Cloud attack paths** | How misconfigurations lead to compromise |

**Certifications:** `AWS Security Specialty`, `AZ-500`, `CCSP`, `CKS`

**Practice ideas:**
- Build a small environment in a free-tier account and secure it step by step
- Write Terraform for a secure setup and scan it for misconfigurations
- Set up logging and alerting for suspicious IAM activity
- Always set **billing alerts** and delete unused resources

> 💡 Choose the cloud most used by the companies you want to work for.

---

### 💻 D. Application Security / DevSecOps

**What you'll focus on:**

| Skill Area | Concepts |
|------------|----------|
| **Secure code review** | Reading code to find vulnerabilities |
| **Security testing types** | **SAST** (analyzes source code), **DAST** (tests running apps), **SCA** (checks third-party dependencies) |
| **Threat modeling** | Identifying risks early using frameworks like **STRIDE** |
| **CI/CD pipeline security** | Adding automated security checks to build and deploy pipelines |
| **Secrets management** | Keeping passwords, tokens, and keys out of code |

**Certifications:** `OSWE`, `GWEB`, relevant secure coding training

**Practice ideas:**
- Review a deliberately vulnerable app's code and document the flaws
- Add SAST and dependency scanning to a GitHub Actions pipeline
- Threat model a simple app using STRIDE
- Find and fix a hard-coded secret, then set up proper secrets management

---

### 📋 E. GRC (Governance, Risk, Compliance)

**What you'll focus on:**

| Skill Area | Concepts |
|------------|----------|
| **Frameworks** | ISO 27001, NIST CSF / 800-53, SOC 2, PCI-DSS, GDPR |
| **Risk assessments** | Identifying, scoring, and prioritizing risks |
| **Policy writing** | Clear, practical security policies and procedures |
| **Audits** | Testing whether controls actually work and collecting evidence |
| **Vendor risk management** | Assessing the security of third-party suppliers |

**Certifications:** `CISA`, `CRISC`, `CISM`, later `CISSP`

**Practice ideas:**
- Map a set of controls to ISO 27001 or NIST CSF
- Write a sample risk register and a security policy
- Create a sample vendor security questionnaire
- Draft an audit checklist and mock audit report

> 💡 GRC rewards strong communication and business understanding as much as technical knowledge.

---

## 🏅 3. Certifications Overview

| Track | Certifications | Notes |
|-------|----------------|-------|
| 🔴 **Pentesting** | `OSCP` → `CRTO`, `OSWE`, `OSEP` | OSCP is the industry benchmark for hands-on pentesting |
| 🔵 **SOC / IR** | `CySA+`, `GCIH`, `GCFA`, `BTL2`, `GCIA` | GIAC certs are respected but expensive |
| ☁️ **Cloud** | `AWS Security Specialty`, `AZ-500`, `CCSP`, `CKS` | Pick based on your chosen cloud |
| 💻 **AppSec** | `OSWE`, `GWEB`, secure coding training | Practical skills matter most |
| 📋 **GRC** | `CISA`, `CRISC`, `CISM`, later `CISSP` | Several require years of work experience |

> ⚠️ **Certification details, prices, prerequisites, and exam formats change.** Always check the official provider's site before committing.

> 💡 **Employers often pay for certifications.** Once you're in a job, ask about a training or cert budget before paying out of pocket.

> 💡 **Don't collect certs for the sake of it.** One cert plus real projects beats five certs with no practical work.

---

## 📈 4. Intermediate Skill Progression

### 🌱 Year 1: Learn the Job
- [ ] Learn your employer's tools, processes, and ticketing systems
- [ ] Find a mentor or a senior colleague to learn from
- [ ] Ask questions, take notes, and document recurring tasks
- [ ] Keep practicing in your home lab after work
- [ ] Earn one cert that matches your track
- [ ] Start automating repetitive tasks with Python, Bash, or PowerShell
- [ ] Keep publishing write-ups, but **never share confidential employer information**

### 🌿 Year 2: Go Deeper and Own More
- [ ] Take on more complex tasks (investigations, assessments, reviews, audits)
- [ ] Specialize inside your track (e.g., AD attacks, detection engineering, one cloud)
- [ ] Build or improve a process, script, or detection that helps your team
- [ ] Mentor newer people or share knowledge in team meetings
- [ ] Present or write about something you learned (blog, internal talk, local meetup)
- [ ] Pursue an intermediate cert (OSCP, GCIH, cloud specialty, CISA, etc.)
- [ ] Practice communicating clearly with technical and non-technical audiences

### 📊 Skill Levels: Where Am I?

| Level | What It Looks Like |
|-------|--------------------|
| **Beginner** | Follows guides and runbooks, needs guidance on most tasks |
| **Junior** | Completes common tasks independently, asks good questions |
| **Intermediate** | Handles complex tasks alone, improves processes, helps others |
| **Advanced** | Leads investigations or projects, designs solutions, mentors others |

### 🧩 Skills That Grow Across Every Track
- **Communication:** Writing reports, explaining risk, and presenting findings
- **Scripting and automation:** Saving time and scaling your work
- **Documentation:** Clear notes and repeatable processes
- **Business understanding:** Knowing why a risk matters to the organization
- **Continuous learning:** Reading research, following news, and trying new tools

---

## ✅ Milestone: Am I Ready for the Next Stage?

You are ready when you have:

- [ ] **Landed your first role** in security or a closely related IT role
- [ ] **Chosen a deep-dive track** and are building depth in it
- [ ] Completed **at least one intermediate certification** or equivalent practical projects
- [ ] Built **real-world experience** you can explain in interviews
- [ ] Contributed something visible: a process improvement, detection, report, tool, or talk
- [ ] Identified your next goal (senior role, new specialization, or leadership path)

---

## 💡 Tips for Success

1. **Take the first job you can.** A helpdesk or SOC L1 role is a launchpad, not a failure.
2. **Learn from people.** A good mentor speeds up your growth dramatically.
3. **Be reliable.** Dependable people get trusted with better work.
4. **Protect confidentiality.** Never publish employer data, tools, or incident details.
5. **Write clearly.** Reports and documentation are valuable in every track.
6. **Keep a "brag document."** Record your wins and projects so resumes and reviews are easy.
7. **Keep learning outside work.** Labs and projects keep your skills sharp.
8. **Watch for burnout.** SOC and IR work can be stressful, so protect your rest and boundaries.
9. **Stay ethical.** Your reputation is your most valuable asset in this industry.

---

## 🗂️ Suggested Folder Structure for Your Repo

```text
Phase-4-Professional-Entry/
├── README.md
├── job-search/
│   ├── resume.md
│   ├── interview-prep.md
│   └── application-tracker.md
├── track-notes/
│   ├── pentesting/
│   ├── soc-ir/
│   ├── cloud/
│   ├── appsec/
│   └── grc/
├── projects/
│   ├── detection-rules/
│   ├── sample-reports/
│   └── automation-scripts/
├── certifications/
│   └── study-notes.md
└── progress-log.md
```

---

## ➡️ What Comes Next

After Year 2, you can aim for **senior roles**, deeper specializations, team leadership, research, speaking, or consulting. The field keeps changing, so keep learning and keep building.

---

*📝 Note: This is a learning roadmap. Your path may look different, and that's completely fine. Stay curious, stay ethical, and keep growing.*
