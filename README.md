
<div align="center">

# 🛡️ Cloud Account Compromised & Unauthorized Access

### Microsoft Entra ID | Splunk Log Analysis | Incident Response

[![Analysis](https://img.shields.io/badge/Analysis-Unauthorized%20Access-blue?style=for-the-badge)](https://github.com/)
[![Tool](https://img.shields.io/badge/Tool-Splunk-green?style=for-the-badge)](https://www.wireshark.org/)

**Incident Investigation Date: 11 February 2026**

</div>

---

## 📌 Overview

This project documents a cloud identity monitoring and security investigation focuses on analyzing Microsoft Entra ID and Microsoft 365 logs to identify suspicious authentication attempts, investigate a potentially compromised cloud identity, and examine post-compromise activities across Microsoft 365 services.

Using Splunk as the primary SIEM platform, the investigation explores authentication events, identity changes, and Microsoft 365 audit activities to understand how attackers can abuse legitimate cloud credentials to access organizational resources.

The project demonstrates how security analysts can use cloud-based logs to detect suspicious behavior, correlate security events, and reconstruct an attack timeline without relying on traditional endpoint or network indicators.

## 🎯 Investigation Objectives

- Understand the role of Microsoft Entra ID as a centralized Identity Provider (IdP).
- Identify common cloud identity threats and security misconfigurations.
- Investigate suspicious authentication attempts using Entra ID Sign-in Logs.
- Identify potentially compromised user accounts and suspicious source IP addresses.
- Analyze Entra ID Audit Logs to detect unauthorized account modifications.
- Investigate Microsoft 365 Unified Audit Logs using Splunk.
- Identify suspicious mailbox activities and potential persistence mechanisms.
- Examine file access and other activities across SharePoint and OneDrive.
- Correlate identity authentication events with post-compromise Microsoft 365 activities.
- Develop an understanding of cloud incident investigation and threat detection

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|:---|:---|
| [Splunk](https://www.splunk.com/) | SIEM platform for searching, monitoring, and analyzing cloud security logs |
| [Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id) | Cloud-based identity and access management (IAM) |
| [Microsoft 365](https://www.microsoft.com/microsoft-365) | Cloud-based productivity, communication, and collaboration services |
| [Splunk Processing Language (SPL)](https://www.splunk.com/) | Query language used to search, filter, analyze, and correlate security events in Splunk |
| [Entra ID Sign-in Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins) | Monitoring and investigating user authentication activities and sign-in events |
| [Entra ID Audit Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-audit-logs) | Monitoring and investigating identity-related activities and administrative changes |
| [Microsoft 365 Unified Audit Log](https://learn.microsoft.com/en-us/purview/audit-solutions-overview) | Investigating and monitoring user activities across Microsoft 365 services |

## 🔍 Investigation Overview & Key Findings

### 1. Microsoft Entra ID Sign-in Log Analysis

Investigated authentication events to understand how suspicious login activity can indicate a compromised cloud identity.

**Key Investigation Areas:**
- Identification of multiple failed authentication attempts.
- Detection of successful authentication following repeated failures.
- Analysis of suspicious source IP addresses and geographic locations.
- Identification of affected user accounts.
- Investigation of applications accessed following authentication.
- Examination of authentication status and error codes.

**Relevant Splunk Query:**

```spl
index=scenario sourcetype="azure:aad:signin"
```

### 2. Entra ID Audit Log Analysis

Examined identity audit events to investigate changes made after a potentially compromised account was accessed.

**Key Investigation Areas:**
- Identification of unauthorized account modifications.
- Analysis of password-related changes.
- Investigation of changes to authentication methods.
- Identification of suspicious administrative activities.
- Examination of the account or application responsible for initiating changes.
- Identification of affected user accounts and modified properties.

**Relevant Splunk Query:**

```spl
index=scenario sourcetype="azure:aad:audit"
```

### 3. Microsoft 365 Audit Log Analysis

Investigated Microsoft 365 Unified Audit Logs to understand activities performed after an attacker gained access to a cloud account.

**Key Investigation Areas:**
- Identification of suspicious Microsoft 365 application activities.
- Investigation of mailbox manipulation.
- Analysis of email-related operations.
- Identification of suspicious email forwarding and inbox rule activities.
- Examination of file access and download activities.
- Investigation of SharePoint and OneDrive activities.
- Analysis of source IP addresses and affected resources.

**Relevant Splunk Query:**

```spl
index=scenario sourcetype="o365:management:activity"
```

### 4. Post-Compromise Activity Investigation

Correlated Entra ID authentication events, identity audit events, and Microsoft 365 activities to understand the potential attack progression.

The investigation demonstrates how attackers can abuse legitimate cloud identities to access sensitive organizational information and manipulate Microsoft 365 services.

---

## 📊 Important Log Fields

| Log Source | Important Fields | Investigation Purpose |
|:---|:---|:---|
| Entra ID Sign-in | `userPrincipalName` | Identify the authenticated user |
| Entra ID Sign-in | `ipAddress` | Identify the source IP address |
| Entra ID Sign-in | `status.errorCode` | Determine authentication results |
| Entra ID Sign-in | `appDisplayName` | Identify accessed applications |
| Entra ID Audit | `activityDisplayName` | Identify performed activities |
| Entra ID Audit | `initiatedBy` | Identify the activity initiator |
| Entra ID Audit | `targetResources` | Identify affected resources |
| M365 Audit | `Operation` | Identify performed operations |
| M365 Audit | `UserId` | Identify the responsible user |
| M365 Audit | `ClientIP` | Identify the source IP address |
| M365 Audit | `Workload` | Identify the Microsoft 365 service |
| M365 Audit | `ObjectId` | Identify the affected resource |

---

## 📂 Repository Structure

```text
📁 M365-Monitoring-Basics
│
├── 📄 README.md
├── 📄 LICENSE
│
├── 📁 report
│   ├── 📄 M365_Monitoring_Investigation_Report.pdf
│   └── 📄 Executive_Summary.md
│
├── 📁 evidence
│   ├── 📄 EntraID-SignIn-Logs.md
│   ├── 📄 EntraID-Audit-Logs.md
│   └── 📄 M365-Audit-Logs.md
│
└── 📁 screenshots
    ├── 📄 SignIn-Investigation.png
    ├── 📄 Identity-Audit-Analysis.png
    └── 📄 M365-Audit-Investigation.png
```

## 📚 Reference

**Original Investigation Scenario & Learning Materials**

[TryHackMe – FineGalo Cloud Account Compromised](https://tryhackme.com/room/m365monitoringbasics)

## ⚠️ Disclaimer

This project is intended for educational and defensive cybersecurity purposes only. The investigation is based on the learning materials and scenario provided by the TryHackMe M365 Monitoring Basics room.

All findings should be interpreted within the context of the provided investigation data. Suspicious activities and artifacts are documented strictly for defensive security monitoring, cloud identity investigation, and incident response purposes.

---

<div align="center">

**Cybersecurity Portfolio Project**

*Cloud Security Monitoring • Identity Investigation • Microsoft 365 Audit Analysis • SIEM Detection*

</div>
