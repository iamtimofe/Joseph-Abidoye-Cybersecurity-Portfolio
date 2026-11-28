# 🔐 Joseph Abidoye – Cybersecurity Portfolio
> SOC Analyst | Blue Team Focus | Diploma in Cyber Security (AltSchool Africa, 2026) | Threat Detection, Incident Response, Cloud Security & GRC

---

## 👨🏽‍💻 About Me

I'm a cybersecurity graduate with a **Diploma in Cyber Security from AltSchool Africa's School of Engineering (November 2026)**, following a year of intensive, hands-on training in networking, Linux systems, cloud security, and security operations.

My learning approach is hands-on and lab-driven, with emphasis on understanding how networks function, how access is controlled, how threats are detected, and how security policies are enforced — across on-prem, cloud, and OSINT/reconnaissance contexts.

Before cybersecurity, I worked in customer operations and reconciliation across fintech and enterprise support environments, which built the habits I bring to SOC work: staying calm under ticket pressure, communicating clearly, and digging until the data makes sense.

My goal is to work as a Tier 1 Security Operations Center (SOC) Analyst / Incident Responder, specializing in threat detection, monitoring, and incident response.

---

## 🎓 Education

**Diploma in Cyber Security** — AltSchool Africa, School of Engineering (Nov 2025 – Nov 2026)  
Credential ID: `REF-HiBbN1o7Gj5QXfevEH` · [📄 View Certificate](Certificates/AltSchool-Africa-Diploma-Cyber-Security.pdf)

**B.Sc. Computer Science** — Lagos State University

---

## 🚀 Featured Projects

### ☁️ AWS Honeytoken Detection & Automated Kill-Switch (Cloud Security)

This project simulates a cloud breach detection and automated response pipeline using a honeytoken secret in AWS Secrets Manager as bait.

Key Components Implemented:
- Dual detection paths: CloudWatch Metric Filters/Alarms **and** EventBridge rules
- Real-time SNS email alerting on unauthorized secret access
- Automated Lambda kill-switch that strips IAM permissions from a compromised user
- Forensic evidence chain: CloudTrail logs, alert emails, IAM state before/after
- Comparative security analysis of detection speed (EventBridge vs. CloudWatch) for a banking-grade use case

📂 View Project:
➡️ [AWS Honeytoken & Kill-Switch Project](Cloud-Security/AWS-Honeytoken-Kill-Switch/README.md)

---

### 🕵️ External Reconnaissance & Attack Surface Mapping (OSINT)

A full reconnaissance and footprinting engagement against an authorized lab domain, combining passive OSINT with active scanning to build a prioritized attack surface.

Key Components Implemented:
- Passive OSINT: Amass, Recon-ng, WHOIS, dig, theHarvester, Google Dorking
- Active scanning: Nmap host discovery, full port/version scan, aggressive scan
- Attack Surface Data Flow Diagram (DFD) mapping entry points to backend microservices
- Risk-based target prioritization (API gateway, legacy web server, SSH, mail server, payment subdomain)

📂 View Project:
➡️ [External Recon & Attack Surface Mapping](OSINT-Recon/AltSchoolAfrica-Recon-Footprinting/README.md)

---

### 📡 Secure Branch Office Network Design (VLAN + ACL Implementation)

This project demonstrates practical implementation of enterprise-style network segmentation and access control using Cisco Packet Tracer.

Key Components Implemented:
- VLAN segmentation (Admin, Sales, IT)
- Inter-VLAN routing (Router-on-a-Stick)
- Trunk port configuration
- Access Control List (ACL) enforcement
- Security validation using ping testing
- Visual topology documentation

📂 View Project:
➡️ [Network Segmentation & ACL Project](Networking/Network-Segmentation-and-ACL.md)

---

### 🛡️ Wazuh Security Monitoring and Compliance (SIEM Lab)

This project showcases the use of **Wazuh SIEM** for real-time security monitoring and compliance auditing.
It highlights how alerts are generated, analyzed, and tied to organizational compliance requirements.

Key Components Implemented:
- Accessed Wazuh dashboard and verified agent connectivity
- Explored logs under *Security Events* and *System Auditing*
- Identified a **File Integrity Monitoring alert**:
  *Integrity checksum changed for `c:\assessment2\joseph_abidoye.txt`*
- Analyzed the alert:
  - **Technical Explanation:** Wazuh detected a mismatch in cryptographic hash values (SHA1/SHA256), indicating file modification.
  - **Importance:** File integrity monitoring is critical for compliance frameworks (e.g., PCI DSS, ISO 27001). Detecting unauthorized changes helps prevent insider threats, malware persistence, and data tampering.

📂 View Project:
➡️ [Wazuh Security Monitoring Project](Wazuh-Security_Monitoring/README.md)

---

> 📁 All GRC work in one place: [GRC Projects index](GRC/README.md)

### 📋 PCI DSS Readiness Project Charter (GRC)

Acting as a Junior GRC Consultant, I drafted the project charter for a fictional organisation, EduServe Africa. The charter set up a six-month Cybersecurity Governance Improvement Project aimed at PCI DSS readiness, with the Head of Risk as executive sponsor and a limited budget.

Key Components Implemented:
- Project charter defining the business case, objectives, scope, and boundaries for PCI DSS readiness
- Stakeholder and governance structure, including sponsor accountability and roles and responsibilities
- Six-month phased timeline with milestones and deliverables
- Risks, constraints, and assumptions, planned around a limited budget
- Delivered in two formats: a 14-slide executive presentation deck and a full written charter document

📂 View Project:
➡️ [PCI DSS Readiness Project Charter](GRC/EduServe-PCI-DSS-Project-Charter/README.md)

---

### 🚨 Ransomware Breach Response & NDPA Regulatory Reporting (GRC / Incident Response)

*AltSchool Africa Semester 4 Capstone.* A fictional Nigerian digital insurance provider, ShieldCover, suffers an unpatched-VPN compromise and ransomware attack that exposes 500,000 customer records (NINs, bank details, ID documents). I wrote the full post-breach response.

Key Components Implemented:
- Five-step breach reporting process under the Nigeria Data Protection Act, including 72-hour NDPC notification
- Executive policy on extortion payments covering legal risk (Terrorism Act 2022, Money Laundering Act 2022, OFAC sanctions), Board oversight, and forensic preservation
- CEO's 30-60-90 day remediation roadmap with measurable success criteria
- Public customer advisory notice written for a non-technical audience

📂 View Project:
➡️ [ShieldCover Breach Response & NDPA Reporting](GRC/ShieldCover-Incident-Response-NDPA/README.md)

---

### ☁️ NDPR Compliance, ISO 27001 & AWS Shared Responsibility (GRC / Cloud Compliance)

*AltSchool Africa Semester 4 Capstone.* A fictional Nigerian fintech, T-Secure Pay, is moving its payment processing system to a hybrid AWS cloud. I mapped security controls to regulatory requirements and split cloud security duties between AWS and the company.

Key Components Implemented:
- Mapped ISO 27001:2022 controls A.5.15 (Access Control) and A.8.24 (Cryptography) to NDPR data-security requirements
- Applied the controls using AWS IAM (RBAC, MFA, access reviews), AWS KMS and TLS
- Assigned five operational tasks to AWS or the customer under the AWS Shared Responsibility Model, with a justification for each

📂 View Project:
➡️ [T-Secure Pay NDPR, ISO 27001 & AWS](GRC/TSecurePay-NDPR-ISO27001-AWS/README.md)

---

## 🧪 Hands-On Labs

### 🔑 Applied Cryptography & Secure Web Server Lab

Hands-on lab covering symmetric and asymmetric encryption, plus a live demonstration of why HTTP exposes data in transit while HTTPS protects it.

Key Components Implemented:
- AES-256-CBC symmetric encryption/decryption with OpenSSL
- RSA-2048 asymmetric key generation, encryption, and decryption
- Apache HTTP server setup with Wireshark packet capture showing plaintext traffic
- Apache HTTPS setup with a self-signed certificate, showing TLS handshake and encrypted traffic in Wireshark

📂 View Lab:
➡️ [Applied Cryptography & HTTPS Lab](Cryptography/Applied-Cryptography-HTTPS-Lab/README.md)

---

### 🖥️ Home Virtual Lab Setup (Kali Linux + Ubuntu)
- Built a virtual lab using VirtualBox
- Configured bridged networking
- Verified IP assignments using `ip a`
- Practiced Linux networking fundamentals
- Troubleshot configuration issues

📂 View Lab:
➡️ [Home Virtual Lab Documentation](Labs/Home-Virtual-Lab-Setup.md)

---

## 🛠️ Technical Foundations

### Networking
- VLAN Configuration
- Inter-VLAN Routing
- Access Control Lists (ACLs)
- Network Segmentation Design
- IP Addressing & Subnetting

### Cloud Security
- AWS CloudTrail, CloudWatch, EventBridge
- AWS Lambda & IAM automated remediation
- AWS Secrets Manager
- Honeytoken-based threat detection

### OSINT & Reconnaissance
- Amass, Recon-ng, theHarvester
- WHOIS & DNS enumeration (dig)
- Nmap host discovery & service/version scanning
- Attack surface mapping (DFD) and risk prioritization

### Cryptography
- Symmetric encryption (AES-256-CBC)
- Asymmetric encryption (RSA-2048)
- TLS/SSL certificate generation
- HTTP vs. HTTPS traffic analysis (Wireshark)

### Governance, Risk & Compliance (GRC)
- PCI DSS readiness planning
- Nigeria Data Protection Act (NDPA) / NDPR compliance & breach notification
- ISO 27001:2022 Annex A control mapping
- AWS Shared Responsibility Model
- Ransomware / extortion payment policy & Board oversight
- Project charter development (scope, objectives, governance)
- Stakeholder mapping & roles/responsibilities
- Risk, constraint & assumption analysis
- Compliance-driven monitoring (File Integrity Monitoring for PCI DSS / ISO 27001)

### Systems
- Linux (Kali & Ubuntu)
- Basic Command-Line Operations
- Virtual Lab Deployment

### Security Principles
- Least Privilege
- Department-Based Access Control
- Logical Network Isolation
- Defense-in-Depth
- Continuous Monitoring & Automated Response

---

## 📈 Current Focus
- Preparing for **CompTIA Security+**
- Deepening SIEM detection engineering (Splunk & Wazuh use cases)
- Packet analysis and network traffic investigation with Wireshark
- Building incident response playbooks and alert triage workflows

---

## 🎯 Career Objective

Actively seeking opportunities as:
- SOC Analyst (Tier 1 / Junior)
- Incident Responder (Entry-Level)
- Cloud Security Analyst (Entry-Level)
- GRC Analyst (Entry-Level)
- NOC Analyst / Entry-Level Network Security

Open to remote and on-site opportunities, including remote roles with international MSSPs and MDR providers.

🔗 Portfolio: [josephabidoyecybersecurity.site](https://josephabidoyecybersecurity.site)

---

## 🌍 Location
Lagos, Nigeria

---

> “Security is built on strong fundamentals, disciplined practice, and continuous improvement.”
