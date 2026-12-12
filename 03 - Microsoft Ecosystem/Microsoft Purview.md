---
type: microsoft-service
category: data-governance
status: learning
tags:
  - microsoft-purview
  - data-governance
  - data-security
---
# Microsoft Purview 
> Unified data governance, security, and compliance solution that manages, protects, and tracks data across Microsoft Fabric, Azure, and AI workloads.

## 1. Overview
Microsoft Purview is Microsoft's unified **data security, compliance, and risk management** suite that protects, monitors, and audits sensitive information across Microsoft Fabric, Microsoft 365, Azure, and AI workloads.

> **2026 Architectural Shift:** In November 2026, Microsoft announced the retirement of *Purview Data Governance* (ending support Nov 2027), consolidating catalog discovery, lineage, and data quality natively into the **Fabric OneLake Catalog**. Purview remains the core platform for **Information Protection (sensitivity labels), Data Loss Prevention (DLP), Audit, Insider Risk, and AI Governance (Data Security Posture Management - DSPM for AI)**.

##### Problems It Solves 
- **Uncontrolled Sensitive Data Exposure:** Detects PII, financial records, and credentials inside Fabric Semantic Models, Lakehouses, and SQL/Mirrored databases before they leak. 
- **Broken Security Downstream (Exports):** Keeps encryption and access controls attached to data even after users export it from Fabric/Power BI to Excel, PDF, or PowerPoint. 
- **AI & Copilot Data Leakage (DSPM for AI):** Prevents Fabric Data Agents and Copilots from surfacing restricted or mislabeled data, while logging AI prompts and responses for compliance and eDiscovery.
- **Audit & Insider Risk Blind Spots:** Tracks who accessed, modified, or exported sensitive Fabric artifacts and flags anomalous activity.

## 2. Configuration & Core
##### Core Capabilities
- **Information Protection (Sensitivity Labels):** Tags Fabric items (Lakehouses, Semantic Models, Reports, Warehouses) with classifications (e.g., Public, General, Confidential, Highly Confidential). Labels inherit downstream from data sources to reports and enforce encryption on supported file exports. 
- **Data Loss Prevention (DLP) for Fabric:** Automatically scans Semantic Models (on publish/refresh) and Lakehouses/Databases (on data updates) for Sensitive Information Types (SITs) like IBANs, SSNs, or credit cards, triggering policy tips, admin alerts, or access restrictions. 
- **Data Security Posture Management (DSPM) for AI:** Discovers sensitive data flowing through Fabric Data Agents and Copilots, applies retention/eDiscovery to AI interactions, and enforces label-based guardrails. 
- **Audit & Insider Risk Management:** Captures Fabric logs in the Purview Audit log and surfaces risky user behaviors (e.g., mass downloads or permission tampering).


##### Key Setup Steps
1. **Enable Tenant Integration in Fabric:** 
	- In the Fabric Admin Portal → Tenant settings → Information protection, enable Allow users to apply sensitivity labels for content (and downstream label inheritance). 
2. **Create & Publish Sensitivity Labels:** 
	- In the Microsoft Purview Portal → Information Protection → Labels, define your label taxonomy (e.g., Confidential — Internal Only), configure encryption/marking rules, and publish them via a Label Policy to target Entra ID users/groups. 
3. **Configure a Fabric DLP Policy:** 
	- In Purview Portal → Data Loss Prevention → Policies, create a Custom policy scoped specifically to Fabric and Power BI workspaces. - Define conditions (e.g., Content contains Sensitive Info Type Finance/PII AND NOT labeled Confidential).
	- Run in Simulation mode first to verify matches without disrupting active workflows, then switch to Enforce (show policy tips, send alerts, or restrict guest/external access). 
4. **Verify Governance Posture in Fabric:** - Open the OneLake Catalog → Govern tab in Fabric to monitor label coverage, DLP policy alerts, and recommended governance actions across workspaces.

##### Implementation
- **Layering with Access Controls:** Purview labels and DLP complement—rather than replace—data-layer access controls. Use OneLake security / RLS / CLS / OLS to control who can query which rows/columns, and use Purview to classify items, catch unlabeled sensitive data uploads, and protect exported files. 
- **Impact on Fabric Data Agents:** When a Lakehouse table or Semantic Model carries a restrictive Purview sensitivity label or triggers a DLP access restriction, the Data Agent inherits that boundary and blocks unauthorized exposure or flags the interaction in Purview Audit/DSPM logs.

## 3. Security and Permissions
Access roles, enforcement boundaries, and integration with data-layer controls (RLS, CLS, OLS, DLP).

## 4. Limitations and Trade-offs
Licensing/SKU constraints, supported workloads, performance/scan overhead, and operational caveats.

## 5. Related Concepts
- [[Fabric Data Agent]] 
- [[Row-Level Security (RLS)]] 
- [[Data Loss Prevention (DLP)]]

## 6. References
- [Microsoft Learn: Microsoft Purview documentation](https://learn.microsoft.com/en-us/purview/)
