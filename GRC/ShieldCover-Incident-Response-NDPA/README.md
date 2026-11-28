# 🚨 ShieldCover Assurance: Cyber Incident Response & NDPA Breach Reporting

![Domain](https://img.shields.io/badge/Domain-GRC%20%2F%20Incident%20Response-blue)
![Regulation](https://img.shields.io/badge/Regulation-NDPA%202023-green)
![Records](https://img.shields.io/badge/Records%20Exfiltrated-500%2C000-red)
![Assessment](https://img.shields.io/badge/AltSchool%20Africa-Semester%204%20Capstone%20(Q1)-purple)

> **AltSchool Africa, School of Engineering: Semester 4 Capstone Project, Question 1.**
> A post-breach regulatory, policy, remediation and communications response for a fictional Nigerian digital insurer, written as the organisation's GRC / incident response lead.

---

## 📌 Table of Contents

- [Scenario](#-scenario)
- [Assessment Brief](#-assessment-brief)
- [Deliverable](#-deliverable)
- [Task 1: Regulatory Breach Reporting under the NDPA](#-task-1-regulatory-breach-reporting-under-the-ndpa)
- [Task 2: Executive Policy Statement on Extortion Payments](#%EF%B8%8F-task-2-executive-policy-statement-on-extortion-payments)
- [Task 3: CEO's 30-60-90 Day Remediation Roadmap](#%EF%B8%8F-task-3-ceos-30-60-90-day-remediation-roadmap)
- [Task 4: Public / Customer Advisory Notice](#-task-4-public--customer-advisory-notice)
- [Skills Demonstrated](#-skills-demonstrated)
- [Key Takeaway](#-key-takeaway)

---

## 🧾 Scenario

**ShieldCover Assurance**, a digital insurance provider, suffered a major cyber incident. Attackers compromised an **unpatched edge VPN device**, **exfiltrated 500,000 customer records** (including NINs, bank details and identity documents) and **deployed ransomware across internal file servers**.

| Incident Attribute | Detail |
|--------------------|--------|
| Initial access | Unpatched edge VPN device |
| Data exfiltrated | 500,000 customer records: NINs, bank details, identity documents |
| Impact | Data theft + ransomware encryption of internal file servers |
| Governing law | Nigeria Data Protection Act (NDPA) 2023, enforced by the NDPC |

---

## 📝 Assessment Brief

1. Outline the step-by-step regulatory breach reporting procedure under the Nigeria Data Protection Act (NDPA). Specify timeframes, required information, and notifications to the Nigeria Data Protection Commission (NDPC) and affected data subjects.
2. Draft an executive policy statement addressing the organisation's stance on extortion payments, legal implications, board oversight, and mandatory forensic preservation steps.
3. Develop a structured 30-60-90 day post-incident remediation roadmap for the CEO covering technical, procedural, and governance fixes.
4. Draft a formal public/customer advisory notice explaining the incident, actions taken, and guidance for customers to protect themselves against identity theft.

---

## 📂 Deliverable

| File | Description |
|------|-------------|
| [📄 Submitted Exam Response (PDF)](ShieldCover_Incident_Response_NDPA.pdf) | Original submission covering all four tasks |

---

## 🧩 Task 1: Regulatory Breach Reporting under the NDPA

### Step 1: Immediate Internal Detection & Containment (Day 0–1)
- Activate the incident response team
- Confirm the incident and gather facts: what data was stolen, how many records, what types of data
- Isolate the compromised VPN and servers
- Preserve all evidence, including logs and system snapshots
- Record the incident in the breach register

### Step 2: Notify the NDPC (within 72 hours)
Send a formal report to the Nigeria Data Protection Commission within **72 hours** of becoming aware of the breach. The report must include:

| Required Information | ShieldCover Detail |
|----------------------|--------------------|
| Nature of the breach | VPN compromise and ransomware |
| Data affected | NINs, bank details, identity documents |
| Number of records | 500,000 |
| Likely consequences | Identity theft and financial fraud |
| Measures taken so far | Containment and investigation |
| Contact point | Data Protection Officer (DPO) contact details |

### Step 3: Notify Affected Data Subjects (within 7 days where possible)
- Write to every affected customer in clear, simple language
- Explain what happened, the risks they face, and what to do (e.g. change passwords, monitor bank accounts)
- Provide a dedicated support channel

### Step 4: Ongoing Updates
- Send the NDPC updates as the investigation progresses
- Respond to regulator enquiries, share evidence and explain the root cause
- Tell customers quickly if new risks or findings emerge
- Notify other relevant parties, such as NIMC (for compromised NINs) and law enforcement

### Step 5: Remediate & Review
- Patch the VPN, restore systems and strengthen access controls
- Conduct a post-incident review and make sure corrective actions are completed

---

## 🏛️ Task 2: Executive Policy Statement on Extortion Payments

> *This policy sets out how ShieldCover handles ransom demands, who makes the decision, and how evidence is protected while staying within the law.*

**ShieldCover's Stance**
We do not pay ransoms by default. Paying does not guarantee we get our data back. It funds criminals, makes us a target again, and does not remove our duty to report to the NDPC, other regulators and customers. We will recover using secure backups and rebuilds. All decisions on ransom demands must be reviewed by the Board of Directors and legal counsel.

**Legal Implications**
Paying a ransom does not remove our duty to notify the NDPC within 72 hours, or to notify affected data subjects. Nigerian law does not generally ban private ransom payments. However, paying sanctioned or terrorist-linked groups may breach the **Terrorism (Prevention and Prohibition) Act 2022**, the **Money Laundering (Prevention and Prohibition) Act 2022** and foreign sanctions such as **OFAC**. Any payment must therefore be fully documented, tax- and AML-compliant, reported to regulators where required, and made only on legal advice.

**Board Oversight**
The Board establishes an **Incident Decision Committee** made up of the CEO, CISO, General Counsel, CFO, DPO and the Board Risk Committee Chair.
- The Board is briefed within **4 hours** of any extortion incident and updated at least every **24 hours**
- All decisions and negotiation records are minuted and retained
- A full lessons-learned report is presented after the incident

**Mandatory Forensic Preservation**
ShieldCover prioritises forensic preservation. System logs, backups and evidence are secured **before** any system changes are made, and certified forensic experts document the attack. ShieldCover commits to working with law enforcement and regulators instead of negotiating with attackers.

---

## 🗺️ Task 3: CEO's 30-60-90 Day Remediation Roadmap

| Phase | Technical | Procedural | Governance |
|-------|-----------|------------|------------|
| **First 30 Days: Immediate Fixes** | Patch VPN and remote access devices; reset all admin passwords and enforce MFA; isolate infected servers and restore from clean backups | Preserve evidence; notify the NDPC within 72 hours; begin forensic investigation; notify customers | Report status to the Board |
| **Next 60 Days: Strengthening** | Deploy monitoring and vulnerability scanning; apply least-privilege access and network segmentation; test backups and recovery | Train staff on phishing and ransomware; launch a support programme for affected customers | Present progress to the Board and Risk Committee |
| **Next 90 Days: Governance & Assurance** | Conduct an independent security assessment; test disaster recovery and business continuity plans | Review vendor contracts for strong data protection clauses; update the risk register | Introduce a cyber risk dashboard; establish a Board-level cybersecurity oversight committee; publish an annual data protection transparency report |

**Measures of Success**
- Vulnerabilities fixed within agreed deadlines
- MFA enforced on all privileged accounts
- Successful backup restoration tests
- Breach notifications delivered on time

---

## 📢 Task 4: Public / Customer Advisory Notice

> *Distributed by email circular and posted on the official website and all social media pages.*

**ShieldCover Assurance: Cybersecurity Incident Update**

Dear Customer,

ShieldCover Assurance recently experienced a cybersecurity incident involving unauthorised access to our systems. During the attack, certain customer records were compromised, including identity and financial information. We have contained the breach and are working closely with regulators, law enforcement and independent security experts to investigate and strengthen our defences.

**Actions we have taken:**
- Isolated affected systems and secured our network
- Engaged independent cybersecurity experts
- Notified the Nigeria Data Protection Commission and law enforcement
- Strengthened security controls and rebuilt affected systems
- Set up a dedicated support line for customers

**What you should do:**
- Stay alert to scams and phishing attempts. ShieldCover will **never** ask for your PIN, OTP or full password.
- Tell your bank that your details may have been exposed and request account monitoring.
- Check your bank and card statements regularly for unusual activity.
- Change your passwords and enable two-factor authentication.
- Report suspected misuse of your National Identification Number (NIN) to NIMC.
- Report fraud to your bank, the Police or the EFCC.

**Contact us:**
- Helpline: xxx-xxx-xxx (Monday – Friday, 8am – 4pm)
- Email: support@shieldcover.org
- Web: www.xxxxxxxxxxxxx.com

We sincerely regret this incident. Protecting your data remains our highest priority.

*Sincerely,*
*ShieldCover Assurance Management Team*

---

## 🧠 Skills Demonstrated

| Area | Skill |
|------|-------|
| Regulatory compliance | NDPA 2023 breach notification, NDPC reporting requirements, data subject notification |
| Incident response | Detection, containment, evidence preservation, recovery, post-incident review |
| Legal & financial risk | Ransom payment risk under terrorism-financing, AML and OFAC sanctions rules |
| Governance | Board oversight structures, decision committees, executive reporting cadence |
| Remediation planning | 30-60-90 day roadmap across technical, procedural and governance fixes |
| Crisis communication | Plain-language customer advisory with actionable identity theft guidance |

---

## 💡 Key Takeaway

A breach response is judged as much by its paperwork and communication as by its technical recovery. Meeting the 72-hour clock, keeping a clear Board decision trail and telling customers plainly what to do are what limit regulatory, legal and reputational damage.

---

[⬅️ Back to GRC Projects](../README.md) · [🏠 Back to Portfolio](../../README.md)
