# ☁️ T-Secure Pay: NDPR Compliance, ISO 27001 Controls & the AWS Shared Responsibility Model

![Domain](https://img.shields.io/badge/Domain-GRC%20%2F%20Cloud%20Compliance-blue)
![Standards](https://img.shields.io/badge/Standards-ISO%2027001%20%7C%20NDPR-green)
![Cloud](https://img.shields.io/badge/Cloud-AWS-orange)
![Type](https://img.shields.io/badge/AltSchool-Semester%204%20Capstone-purple)

> **Scenario:** T-Secure Pay is a fictional Nigerian fintech moving its legacy payment processing system from on-premises to a **hybrid AWS cloud**. It handles sensitive customer and financial data, so that data must stay confidential, accurate and available before, during and after the migration. I mapped **ISO 27001** controls to **NDPR** data-security requirements and split cloud security duties between AWS and T-Secure Pay under the **Shared Responsibility Model**.

---

## 📂 Deliverable

| File | Description |
|------|-------------|
| [📄 Full Exam Response (PDF)](TSecurePay_NDPR_ISO27001_AWS.pdf) | Complete answer to both tasks |

---

## 🔐 Task 1: ISO 27001 Controls That Support NDPR Data Security

The NDPR requires organisations to protect personal data from unauthorised access, loss, damage or alteration. Two ISO 27001:2022 Annex A controls address this directly:

| Control | How T-Secure Pay Applies It | How It Satisfies the NDPR |
|---------|-----------------------------|---------------------------|
| **A.5.15 Access Control** | Role-based access (RBAC) for staff, admins, developers and vendors; MFA; regular access reviews to remove stale accounts; **AWS IAM** to control cloud permissions | Protects personal data against unauthorised access and reduces insider threats, exposed payment records and compromised accounts |
| **A.8.24 Use of Cryptography** | Encrypt data at rest with **AWS KMS**-managed keys and in transit with **TLS** between on-prem systems, AWS and customer apps; restrict, rotate and monitor keys | Makes data unreadable if storage is breached or traffic is intercepted during migration, which limits harm and breach-notification impact |

---

## ⚖️ Task 2: AWS Shared Responsibility Model

| Task | Responsibility | Justification |
|------|----------------|---------------|
| Physical security of the data centre | **AWS** | AWS owns and operates the facilities: security *of* the cloud |
| Configuring the guest OS (EC2) | **T-Secure Pay** | The customer owns the EC2 operating system and must harden it, patch it and control access to it |
| Patching the underlying virtualisation software | **AWS** | The hypervisor and host infrastructure are fully managed by AWS and not accessible to customers |
| Managing IAM users | **T-Secure Pay** | The customer decides who gets an account and what each one can do |
| Disposal of decommissioned hard drives | **AWS** | AWS owns the physical drives and must securely wipe or destroy them; T-Secure Pay still deletes its own data when it is no longer needed |

**Summary:** AWS secures the physical buildings, hardware, network and virtualisation layer. T-Secure Pay secures its data, access, operating systems, encryption, account monitoring and applications.

---

## 🧠 Skills Demonstrated

- Mapping ISO 27001:2022 Annex A controls to regulatory requirements (NDPR)
- Cloud migration security planning for regulated fintech environments
- AWS security services: IAM, KMS, TLS in transit
- Applying the AWS Shared Responsibility Model to real operational tasks
- Data protection by design: least privilege, MFA, encryption, key management

---

## 💡 Key Takeaway

Moving to the cloud doesn't move compliance responsibility to the cloud provider. AWS secures the infrastructure, but under the NDPR, T-Secure Pay stays accountable for who can reach its customers' data and whether that data is encrypted.

---

[⬅️ Back to Portfolio](../../README.md)
