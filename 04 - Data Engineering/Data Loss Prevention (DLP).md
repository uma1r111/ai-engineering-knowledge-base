---
type: concept
category: data-security
status: learning
tags:
  - data-security
  - data-governance
---

# Definition
Data Loss Prevention (DLP) is a security and compliance capability that automatically detects, monitors, and protects sensitive information such as Personally Identifiable Information (PII), financial records, or confidential business data from unauthorized access, sharing, or leakage. Rather than relying solely on manual user permissions, DLP inspects data content and metadata to enforce automated governance policies across storage, analytics, and AI tools.

# How It Works
DLP scans data payloads, schemas, and sensitivity labels against predefined rules (such as regex patterns, sensitive information types, or Microsoft Purview classifications). When sensitive data is detected, it triggers automated protective actions such as alerting administrators, displaying policy tips to users, blocking external sharing, or preventing AI agents from surfacing restricted data in responses.

# Example
A Lakehouse table or Power BI semantic model contains customer Social Security Numbers or credit card details. When a Microsoft Purview DLP policy detects that sensitive information type, it automatically flags the asset, notifies data stewards, restricts unauthorized external sharing, and blocks a Fabric Data Agent from surfacing those sensitive values to non-compliant users.

# Where Is It Used?
- **SQL Server:** Not a native T-SQL engine feature; typically paired with Microsoft Purview data discovery/classification or Dynamic Data Masking (DDM) and TDE for data protection.
- **Power BI / Microsoft Fabric:** Enforced through [[Microsoft Purview]] DLP policies for Fabric, which automatically scan semantic models, lakehouses, KQL databases, and mirrored databases for sensitive info types and sensitivity labels—and integrate with Fabric Data Agents to block policy-violating queries or outputs.

## Key Takeaway
While RLS, OLS, and CLS restrict **who** can query specific rows, tables, or columns, DLP inspects **what the data actually contains** to detect sensitive information and prevent unauthorized exposure or leakage across Fabric and AI workloads.

# References
- [Microsoft Learn: Data loss prevention policies for Fabric and Power BI](https://learn.microsoft.com/en-us/purview/dlp-powerbi-get-started)
- [Microsoft Learn: Use Microsoft Purview to protect Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/governance/use-microsoft-purview-to-protect-fabric)
