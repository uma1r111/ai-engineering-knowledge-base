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





