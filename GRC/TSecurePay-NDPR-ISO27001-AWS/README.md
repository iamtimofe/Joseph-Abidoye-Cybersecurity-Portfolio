# ☁️ T-Secure Pay: NDPR Compliance, ISO 27001 Controls & the AWS Shared Responsibility Model

![Domain](https://img.shields.io/badge/Domain-GRC%20%2F%20Cloud%20Compliance-blue)
![Standards](https://img.shields.io/badge/Standards-ISO%2027001%20%7C%20NDPR-green)
![Cloud](https://img.shields.io/badge/Cloud-AWS%20Hybrid-orange)
![Assessment](https://img.shields.io/badge/AltSchool%20Africa-Semester%204%20Capstone%20(Q3)-purple)

> **AltSchool Africa, School of Engineering: Semester 4 Capstone Project, Question 3.**
> A compliance and cloud-security analysis for a fictional Nigerian fintech moving payment processing to a hybrid AWS environment, written for a Board concerned about NDPR compliance.

---

## 📌 Table of Contents

- [Scenario](#-scenario)
- [Assessment Brief](#-assessment-brief)
- [Deliverable](#-deliverable)
- [Task 1: ISO 27001 Controls That Support NDPR Data Security](#-task-1-iso-27001-controls-that-support-ndpr-data-security)
- [Task 2: AWS Shared Responsibility Model](#%EF%B8%8F-task-2-aws-shared-responsibility-model)
- [Skills Demonstrated](#-skills-demonstrated)
- [Key Takeaway](#-key-takeaway)

---

## 🧾 Scenario

**T-Secure Pay**, a mid-sized Nigerian fintech company, is migrating its legacy **on-premises payment processing system** to a **hybrid cloud environment on AWS**. The company handles **Sensitive Personal Information (SPI)** and financial data. The Board is concerned about regulatory compliance under the **NDPR** and wants a structured approach to managing security risk during the transition.

---

## 📝 Assessment Brief

**Task 1:** T-Secure Pay must comply with the NDPR (Nigeria Data Protection Regulation). Select two specific controls from the ISO 27001 framework and explain how implementing these controls helps satisfy an NDPR requirement regarding "Data Security and Protection."

**Task 2:** Using the AWS Shared Responsibility Model, categorise the following tasks as either the responsibility of AWS or T-Secure Pay, with a one-sentence justification for each:
1. Physical security of the data centre
2. Configuration of the guest operating system (EC2 instance)
3. Patching the underlying virtualisation software
4. Managing Identity and Access Management (IAM) users
5. Disposal of decommissioned hard drives

---

## 📂 Deliverable

| File | Description |
|------|-------------|
| [📄 Submitted Exam Response (PDF)](TSecurePay_NDPR_ISO27001_AWS.pdf) | Original submission covering both tasks |

---

## 🔐 Task 1: ISO 27001 Controls That Support NDPR Data Security

T-Secure Pay handles sensitive customer and financial data, so it must keep that information confidential, accurate and available **before, during and after** the migration. The NDPR requires organisations to put appropriate measures in place to protect personal data from unauthorised access, loss, damage or alteration.

Two ISO 27001:2022 Annex A controls help T-Secure Pay meet this requirement:

### Control 1: Access Control (ISO 27001 Annex A 5.15)

**How T-Secure Pay applies it**
- Set clear rules on who can access what: staff, admins, developers and third-party vendors get access only to the systems and data their job requires
- Assign permissions by role (**RBAC**) and enforce **multi-factor authentication (MFA)**
- Review user accounts regularly and remove access that is no longer needed
- Use **AWS Identity and Access Management (IAM)** to control who can do what in the cloud

**How it satisfies the NDPR**
This control supports the NDPR's requirement to protect personal data against unauthorised access. By restricting access to sensitive customer information, T-Secure Pay reduces the risk of insider threats, unauthorised exposure of payment records and compromised accounts.

### Control 2: Use of Cryptography (ISO 27001 Annex A 8.24)

**How T-Secure Pay applies it**
- Encrypt sensitive customer and financial data **at rest and in transit**
- Use **AWS Key Management Service (KMS)** to manage the keys that protect stored data
- Use **TLS** to protect data moving between on-premises systems, AWS and customer applications
- Keep encryption keys secure: restrict them to a small number of people, rotate them regularly and monitor them for misuse

**How it satisfies the NDPR**
Encryption makes data unreadable if storage is breached or traffic is intercepted during migration. This directly meets the requirement for secure storage and protection against unauthorised access, and it limits the harm and breach-notification impact if a compromise occurs.

### Summary

| ISO 27001 Control | AWS Implementation | NDPR Requirement Addressed |
|-------------------|--------------------|----------------------------|
| A.5.15 Access Control | IAM, RBAC, MFA, access reviews | Protection against unauthorised access |
| A.8.24 Use of Cryptography | KMS (at rest), TLS (in transit), key rotation | Secure storage and transmission; reduced breach impact |

---

## ⚖️ Task 2: AWS Shared Responsibility Model

| # | Task | Responsibility | Justification |
|---|------|----------------|---------------|
| 1 | Physical security of the data centre | **AWS** | AWS owns and operates the facilities, so it is responsible for security *of* the cloud, including physical access, surveillance and the buildings themselves. |
| 2 | Configuration of the guest OS (EC2 instance) | **T-Secure Pay** | The operating system on an EC2 instance belongs to the customer, so T-Secure Pay must configure it securely, apply updates and control who can use it. |
| 3 | Patching the underlying virtualisation software | **AWS** | The hypervisor and host infrastructure are managed entirely by AWS and are not accessible to customers. |
| 4 | Managing IAM users | **T-Secure Pay** | T-Secure Pay decides who gets an account and what each person can do, so it must create, manage and review these accounts. |
| 5 | Disposal of decommissioned hard drives | **AWS** | AWS owns the physical drives and must securely wipe or destroy them when they are retired; T-Secure Pay remains responsible for deleting its own data when it is no longer needed. |

**In summary:** AWS protects the physical buildings, hardware, network and the virtualisation layer that runs the servers. T-Secure Pay protects its customers' data, controls who has access, configures its operating systems securely, encrypts information, monitors activity in its cloud account and keeps its applications secure.

---

## 🧠 Skills Demonstrated

| Area | Skill |
|------|-------|
| Control mapping | ISO 27001:2022 Annex A controls mapped to NDPR data security requirements |
| Cloud security | AWS IAM, KMS and TLS applied to a regulated payment workload |
| Cloud governance | Applying the AWS Shared Responsibility Model to real operational tasks |
| Data protection | Least privilege, MFA, encryption at rest and in transit, key management |
| Board communication | Explaining compliance risk in a structured, decision-ready format |

---

## 💡 Key Takeaway

Moving to the cloud doesn't move compliance responsibility to the cloud provider. AWS secures the infrastructure, but under the NDPR, T-Secure Pay stays accountable for who can reach its customers' data and whether that data is encrypted.

---

[⬅️ Back to GRC Projects](../README.md) · [🏠 Back to Portfolio](../../README.md)
