# Implementing Microsoft Purview in a Fabric-based Budget Management application

> **If an organization hired us to secure and govern this entire platform using Microsoft Purview, what would we actually implement, where would we implement it, and how would all the components work together?**

## Business scenario

The platform allows clients to:
- Connect their financial data sources.
- Upload budget and expenditure reports.
- Automatically ingest and transform financial data.
- Map their data to a standardized financial model using AI.
- View budget dashboards.
- Ask questions through an AI-powered Data Agent.
- Receive alerts when budgets exceed predefined limits.
- 
The platform uses Microsoft Fabric as its central analytics environment.


## Existing Architecture
The architecture pulls data from three sources: AWS S3, Azure Blob, and SharePoint into a Microsoft Fabric ingestion framework powered by connectors, pipelines, and notebooks. From there, the data moves through a medallion lakehouse pipeline: **Bronze** (raw and normalized), **Silver** (cleaned), and **Gold** (business-ready). Next, an **AI semantic mapping** layer aligns incoming client schemas to the standard financial model, prompting users for confirmation whenever a match is uncertain. Finally, the structured data feeds into a **Semantic Model** and a **Data Agent**, which together power the **Budget Management application** with dashboards, Q&A, alerts, and role-based access.

## The security and governance problems
The company identifies these problems:

1. Sensitive financial documents are not consistently classified.
2. Employees may share client documents externally.
3. There is no centralized view of sensitive information.
4. Different teams have inconsistent access to governance tools.
5. There are no standardized retention rules.
6. The organization cannot easily investigate who accessed or shared sensitive information.
7. AI agents may interact with confidential client information.
8. Data is copied through multiple Fabric layers, making governance more complicated.
9. Security administrators cannot easily assess the overall data security posture.


## Governance architecture before configuring Purview

|Control area|Responsibility|Main Purview capabilities|
|---|---|---|
|Governance administration|Who can manage governance?|Role groups|
|Data discovery|Where is sensitive data?|Data connectors, Data Explorer|
|Data protection|How is sensitive information protected?|Information Protection, Sensitivity Labels, DLP|
|Data lifecycle|How long should data be retained?|Data Lifecycle Management|
|Security monitoring|Where are the risks and suspicious activities?|DSPM, DSPM for AI, Audit, Insider Risk Management, Compliance solutions|

We need two complementary security layers:
- **Microsoft Purview:** Information classification, compliance, protection policies, monitoring and governance insights.
- **Microsoft Fabric and application security:** Actual workload permissions, tenant isolation, data access and query authorization


## Implementation Plan - Roles

Employee:

| Team                    | Responsibility                                |
| ----------------------- | --------------------------------------------- |
| Platform administrators | Manage Fabric and application infrastructure  |
| Security team           | Manage DLP and security policies              |
| Data governance team    | Manage classification and data discovery      |
| Compliance team         | Manage retention and compliance requirements  |
| Investigators           | Investigate incidents and suspicious activity |
We can assign Purview role groups as follows:

| Purview role group            | Assigned team                    | Why                                      |
| ----------------------------- | -------------------------------- | ---------------------------------------- |
| Compliance Administrator      | Senior compliance administrators | Overall compliance administration        |
| Security Administrator        | Security team                    | Security-related configuration           |
| Information Protection Admins | Data governance administrators   | Manage sensitivity-label configuration   |
| Data Explorer List Viewer     | Selected governance analysts     | View sensitive items and their locations |
| DLP Compliance Management     | DLP administrators               | Manage DLP policies                      |
| Audit Reader / Audit Manager  | Audit team                       | Search and manage audit records          |
| eDiscovery Manager            | Legal team                       | Manage legal cases and searches          |
|                               |                                  |                                          |
> **Existing rayfin application role model stays separate. A user can be a Client A Finance Manager without having any Purview administrative role.


## Implementation Plan - connect and discover the data

**A. Application ingestion connectors:**
These are the connectors development team builds or configures to move client data into Fabric.

|Source|Your application's approach|
|---|---|
|S3|Access key, secret, region, bucket|
|Azure Blob|SAS token and folder|
|SharePoint|Fabric shortcut or Graph API|

**B. Purview data connectors**
These are used for supported data discovery and classification workflows. For example, the older Purview Data Map architecture includes connectors for scanning Amazon S3 and supported Azure sources to discover metadata and sensitive information.

>**Microsoft has announced the retirement of its legacy Unified Catalog and classic Data Map governance capabilities.**

Client A uploads:
```
Budget-2026.xlsx
    Employee-Salaries.xlsx
    Supplier-Payments.csv
    Department-Expenses.parquet
```

The governance team wants to understand:
- Which files contain sensitive financial information?
- Which documents contain employee information?
- Which documents are already labeled?
- Which documents have retention requirements?
- Which locations contain potentially exposed data?

For supported Microsoft 365 locations, Information Protection classification, Sensitive Information Types and Data Explorer can provide this visibility.

For Fabric, use the Fabric-native governance and supported Purview integration capabilities.


## Implementation Plan - Information Protection and Sensitivity labels 
|Label|Meaning|Example|
|---|---|---|
|Public|Approved for public distribution|Published company report|
|General|Routine internal information|Internal operational documents|
|Confidential|Sensitive business/client information|Budget reports and supplier payments|
|Highly Confidential|Highly sensitive information|Employee salaries and restricted financial records|
We publish these labels to the relevant employees through Purview label policies.

**Label: Confidential**
Business-sensitive
- Classification: Confidential.
- Watermark: CONFIDENTIAL.
- Authorized users: Approved Finance employees and client representatives.
- External sharing: Restricted through applicable SharePoint and DLP controls.

**Label: Highly Confidential**
Restricted

- Classification: Highly Confidential.
- Watermark: HIGHLY CONFIDENTIAL.
- Authorized users: Explicitly approved groups.
- Access: Strictly restricted.

A practical deployment sequence:
1. Create the labels.
2. Publish them to a small pilot group.
3. Test manual labeling and encryption.
4. Test SharePoint/OneDrive behavior.
5. Introduce recommended or automatic labeling.
6. Expand to the wider organization.

**Next, we apply labels to supported Fabric items**
Like Client Bronze Lakehouse is classified as **Confidential**
Where supported, labels can propagate through Fabric lineage relationships.
You should explicitly configure and test Fabric item labeling, source-label inheritance where supported, downstream inheritance and export behavior


## Implementation Plan - Data Explorer
Identify all documents containing sensitive financial information.
**Microsoft Purview → Solutions → Information Protection → Explorers → Data Explorer**

They can explore supported items classified using:
- Sensitive Information Types.
- Sensitivity Labels.
- Retention Labels.

This gives the governance team a way to identify unclassified documents and assess the coverage of their classification system.

### **Example investigation**

The analyst filters for:

**Sensitive Information Type → Financial information**

They discover that a supplier payment file contains sensitive financial identifiers but does not have a sensitivity label.

The analyst can then:

1. Review the classification result.
    
2. Identify the document and its location.
    
3. Determine the appropriate label.
    
4. Apply the label or update the automatic-labeling policy.
    
5. Verify the result in a later review.
    

Data Explorer is an investigation and visibility tool.


## Implementation Plan - Data Loss Prevention (DLP)
Now we know which documents are sensitive.

#### DLP-01 — Protect confidential client documents
**Scenario:** An employee attempts to share Client A's Confidential budget spreadsheet with an external recipient.

| Setting              | Value                                                   |
| -------------------- | ------------------------------------------------------- |
| Policy name          | DLP-01-Client-Confidential                              |
| Location             | SharePoint and OneDrive                                 |
| Condition            | Sensitivity label = Confidential or Highly Confidential |
| Additional condition | External sharing                                        |
| Action               | Restrict or block external access where supported       |
| Alert                | Notify security administrators                          |

#### DLP-02 — Protect sensitive financial information in Fabric
**Scenario:** A Fabric Lakehouse or semantic model contains sensitive financial information.

| Setting           | Value                                                |
| ----------------- | ---------------------------------------------------- |
| Policy name       | DLP-02-Fabric-Financial-Data                         |
| Location          | Fabric and Power BI                                  |
| Condition         | Sensitive Information Type or sensitivity label      |
| Example detection | Supported financial identifiers                      |
| Action            | Policy tip, alert or restrict access where supported |
| Alert             | Notify Fabric security administrators                |
if the semantic model contains sensitive information that matches the configured policy, Purview can generate an alert and apply supported actions.


#### DLP-03 — Protect sensitive information used with AI
**Scenario:** An employee copies a confidential financial document into an unapproved external AI application.

| Setting     | Value                                           |
| ----------- | ----------------------------------------------- |
| Policy name | DLP-03-AI-Data-Protection                       |
| Locations   | Supported endpoint and AI application locations |
| Condition   | Sensitive information or sensitivity label      |
| Action      | Warn, block or restrict where supported         |
| Alert       | Notify security team                            |
This is particularly useful when employees use AI applications outside the company's approved environment.


Use this sequence:
1. Create the policies.
2. Start in simulation mode where supported.
3. Review matches and false positives.
4. Adjust conditions.
5. Test with a controlled set of users and documents.
6. Enable enforcement.
7. Monitor alerts and policy effectiveness.


## Implementation plan - Data Lifecycle Management
The compliance team defines a retention schedule based on legal, regulatory, contractual and business requirements.

#### Retention schedule
|Data category|Example period|Retention method|
|---|---|---|
|General internal documents|3 years|Retention policy|
|Financial budget reports|7 years|Retention label or policy|
|Audit reports|7 years|Retention label|
|Client contracts|Contract-specific period|Retention label|

#### Configure retention policies
For SharePoint, we can create:

RET-01-Financial-Documents

|Setting|Configuration|
|---|---|
|Location|Finance SharePoint site|
|Retention|7 years|
|Start event|Document creation|
|End action|Delete after retention|

> if Client A terminates its contract, the application should initiate an approved deletion workflow across the client's Bronze, Silver and Gold data, associated files, and other relevant downstream assets.
>
> That workflow should account for legal holds, retention obligations, audit evidence, and the organization's deletion policy.


## Implementation Plan - Compliance Solutions

>Not every Purview compliance solution needs to be enabled for every project. The important thing is to identify the actual business requirement behind each one.

#### Audit
**Business requirement:** The organization needs to know who performed sensitive operations.
Examples:
- Who changed a SharePoint document's permissions?
- Who accessed or downloaded a document?
- Who modified a sensitivity label?
- Who changed a DLP policy?
- Who performed relevant Fabric or AI-related activities?

If an employee shares a financial report externally, the security team can search for the relevant sharing activities and investigate the timeline.

#### Compliance Manager
**Business requirement:** Org must demonstrate that it follows applicable compliance requirements.

Implementation:
1. Open Compliance Manager.
2. Select the relevant assessment template.
3. Review applicable controls.
4. Assign improvement actions to responsible teams.
5. Record implementation evidence.
6. Track the organization's compliance posture.

The company might use an applicable data-protection or information-security assessment to track controls for access, encryption, retention and incident management.

#### Records Management

**Business requirement:** Certain financial and legal documents must be managed as official records.

For example:
- Approved audit reports.
- Executed client contracts.
- Official financial statements.

The organization can declare eligible content as records or regulatory records, configure event-based retention where supported.


## Implementation plan - DSPM and DSPM for AI

- Are confidential files still being shared externally?
- Are too many assets missing sensitivity labels?
- Are DLP policies covering the right locations?
- Are employees using risky AI applications?
- Are AI agents interacting with sensitive information?

This is where DSPM becomes the central monitoring and posture-management layer.


#### DSPM identifies a governance gap

Suppose the dashboard highlights a problem:

**A large number of sensitive documents are not adequately classified.**

The security team investigates:

1. Open the relevant security objective.
2. Review the affected assets.
3. Identify documents without sensitivity labels.
4. Check whether the classification rules cover those documents.
5. Improve the relevant labeling policy.
6. Review the results after processing.

This creates a continuous improvement cycle rather than a one-time security configuration.


#### DSPM for AI - securing AI usage
Connecting DSPM to the Data Agent in your application.

an employee asks:
**Show me the employee salary information for Client.**

The Data Agent accesses a semantic model containing financial and employee data.

The security team wants visibility into:

- Which AI agents are in use.
- Which supported AI interactions involve sensitive information.
- Whether employees are using unapproved AI applications.
- Whether existing DLP and information-protection controls cover the AI usage.

The organization can then use appropriate controls:

|Risk|Relevant control|
|---|---|
|Unapproved AI application usage|Supported endpoint DLP and AI app controls|
|Sensitive document exposed to AI|Sensitivity labels and applicable DLP|
|Excessive Data Agent permissions|Fabric permissions and semantic-model security|
|Suspicious AI-related activity|Audit and Insider Risk Management|
|Overall AI data-security exposure|DSPM and AI Observability|

## End to end Flow

**1. Document uploaded**
Client A uploads `Employee-Salaries.xlsx` to SharePoint.
###### Data Connectors / Ingestion
(The application's SharePoint connector ingests the approved file into Fabric.)

**2. Sensitive information identified**
Purview classification detects relevant sensitive information.
###### Information Protection / Data Explorer
The document is classified as **Highly Confidential.**

**3. Protection applied**
The published sensitivity label applies the configured encryption and content markings.
###### Sensitivity Labels

**4. External sharing attempt**
An employee tries to share the spreadsheet with an external recipient.
###### DLP
The applicable policy restricts the sharing action and generates an alert.

**5. Security alert generated**
The security team receives an alert and checks the relevant activity.
###### Audit
They investigate who shared the file and the related actions.

**6. Posture gap identified**
DSPM helps the security team review the exposure and identify whether similar documents are at risk.
###### DSPM

**8. Record retention**
The document remains subject to its applicable retention policy or label.
###### Data Lifecycle Management



1. **Discover** — Understand where your data lives.
2. **Classify** — Identify its sensitivity.
3. **Protect** — Apply labels and DLP controls.
4. **Retain** — Define how long data should exist.
5. **Monitor** — Capture relevant activities.
6. **Investigate** — Respond to security and compliance incidents.
7. **Improve** — Use DSPM to identify gaps and continuously strengthen your posture.


## Related Topics
[[Microsoft Purview]]
[[Purview Compliance Solutions]]
[[Purview Data Connectors]]
[[Purview Data Explorer]]
[[Purview Data Lifecycle Management]]
[[Purview DLP Policies]]
[[Purview DSPM]]
[[Purview Information Protection]]
[[Purview Role Groups]]
[[Purview Sensitivity Labels]]
