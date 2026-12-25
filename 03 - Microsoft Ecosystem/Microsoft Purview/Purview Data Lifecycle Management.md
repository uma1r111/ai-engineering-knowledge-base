
## Overview - What problem does it solve ?
Information Protection determines how sensitive data should be protected.
Data Lifecycle Management determines how long information should exist.
Organizations accumulate enormous amounts of data:
- Old financial reports.
- Expired contracts.
- Employee records.
- Email communications.
- Outdated documents.

Keeping everything forever creates unnecessary storage costs, security exposure and compliance risks.

DLM helps organizations:

1. Retain information for a defined period.
2. Prevent premature deletion when retention is required.
3. Automatically delete information when it is no longer required.
4. Apply different retention rules to different types of information.

## Retention Policies and Retention Labels

##### A. Retention Policies
A retention policy applies rules to a **container or location**.

For example:

You have a SharePoint site containing 10,000 financial documents. Instead of configuring retention individually for every document, you create one policy:

- Location: Finance SharePoint site.
- Retention period: 7 years.
- Action: Retain, then delete.

All eligible content within the configured location inherits the policy.

##### B. Retention Labels
A retention label applies rules to **individual items**, such as a specific document or email.

Suppose the same SharePoint site contains:

- Normal budget reports: 3 years.
- Financial audit reports: 7 years.
- Legal contracts: 10 years.

A single retention policy might not provide the item-level distinctions you need. Retention labels let you apply different rules to individual documents.


## What happens when the retention period ends?

You can configure different outcomes:

| Configuration      | What happens?                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| Retain only        | Content is retained for the configured period; no automatic deletion is specified by that setting. |
| Delete only        | Content is eligible for deletion after the configured period.                                      |
| Retain then delete | Content is retained for the required period and then becomes eligible for deletion.                |

**Example: 7-year financial record retention**

1. **Year 0 — Document created**
    The retention clock starts based on the configured rule.
    
2. **Years 1–6 — Retention period**
    The document is protected against ordinary premature deletion under the retention configuration.
    
3. **Year 7 — Retention period ends**
    The document becomes eligible for the configured deletion or disposition process.
    
4. **Deletion processing**
    Microsoft 365 performs deletion according to the workload's processing and retention behavior.


## Fabric Lifecycle Management
Fabric has its own OneLake lifecycle management

Microsoft Fabric provides a feature called **OneLake lifecycle management**.

It lets you move less frequently accessed files to cheaper storage tiers.

For example:
- Files not modified for 30 days → Cool storage.
- Files not modified for 90 days → Cold storage.

You configure it through:
1. Open your Fabric workspace.
2. Go to Workspace settings.
3. Expand OneLake.
4. Select Lifecycle management.
5. Create a rule with the appropriate conditions and storage tier.

A few important details:
- Each workspace has one lifecycle policy, with up to 10 rules.
- Policies attempt to run daily.
- Storage tiers have minimum retention periods and associated transaction costs.

This is **storage tiering, not automatic data deletion**.


## How Information Protection, DLP and DLM work together
A client uploads an employee salary spreadsheet to SharePoint.


##### Step 1 — Information Protection
**Classify the document**
Purview identifies sensitive financial or personal information and applies a Highly Confidential sensitivity label.

##### Step 2 — DLP
**Prevent inappropriate sharing**
A DLP policy detects the sensitive content and blocks or restricts external sharing where the configured workload supports that action.

##### Step 3 — Data Lifecycle Management
**Manage how long it is retained**
A retention policy or label ensures the document is retained for the required period and then becomes eligible for deletion.

| Purview capability        | Main question                                          |
| ------------------------- | ------------------------------------------------------ |
| Information Protection    | What sensitivity does this data have?                  |
| DLP                       | Is someone trying to share or move it inappropriately? |
| Data Lifecycle Management | How long must we keep it?                              |


## References

**Data Lifecycle Management**
[Learn about Data Lifecycle Management](https://learn.microsoft.com/microsoft-365/compliance/data-lifecycle-management?utm_source=chatgpt.com)
[Retention policies and retention labels](https://learn.microsoft.com/en-us/purview/retention?utm_source=chatgpt.com)
[Create and configure retention policies](https://learn.microsoft.com/en-us/purview/create-retention-policies?WT.mc_id=EM-MVP-4028970&utm_source=chatgpt.com)

**Fabric lifecycle**

[OneLake lifecycle management](https://learn.microsoft.com/en-us/fabric/onelake/onelake-lifecycle-management?utm_source=chatgpt.com)
[Configure OneLake file-level soft delete](https://learn.microsoft.com/en-us/fabric/onelake/configure-soft-delete?utm_source=chatgpt.com)
[Retention and recovery in Fabric](https://learn.microsoft.com/en-us/fabric/admin/retention-recovery?utm_source=chatgpt.com)

## Related Topics
[[Data Loss Prevention (DLP)]]
[[Purview DLP Policies]]
[[Purview Information Protection]]
[[Purview Sensitivity Labels]]
