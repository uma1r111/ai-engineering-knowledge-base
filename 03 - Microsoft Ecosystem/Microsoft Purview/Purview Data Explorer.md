## Overview - What problem does data explorer solve ?

Imagine your Budget Management application has 20 clients, each uploading multiple financial documents through SharePoint.

Over time, your organization accumulates:

- Budget spreadsheets
- Financial statements
- Department expenditure reports
- Bank account information etc

**How do we know where sensitive information exists across our organization's Microsoft 365 environment?**

We could manually inspect every SharePoint folder and document, but that would be inefficient and difficult to maintain. This is where Microsoft Purview Data Explorer becomes useful.
Data Explorer provides a view of items that have been identified through data classification, including:

- Sensitive Information Types (SITs).
- Sensitivity labels.
- Retention labels.

| Deaprtment | Account | Amount  |
| ---------- | ------- | ------- |
| IT         | 1234567 | 500,000 |
| HR         | 7654321 | 250,000 |
| Finance    | 1122334 | 350,000 |
Purview can identify supported sensitive information, such as bank account numbers, and associate the file with the relevant Sensitive Information Type.


## Three types of information Data Explorer shows

| Classfication               | Meaning                                               | Budget Example       |
| --------------------------- | ----------------------------------------------------- | -------------------- |
| Sensitive Information Types | Identifies particular sensitive data patterns         | Bank account numbers |
| Sensitivity Labels          | Indicates how sensitive or confidential a document is | Confidential Budget  |
| Retention Labels            | Defines how long a document should be retained        | Retain for 7 years   |

###### Sensitive Information Types (SITs)
These identify sensitive information based on patterns, keywords, validation and other detection methods.

Microsoft provides built-in types such as:
- Credit card numbers
- Bank account numbers
- National identification numbers
- Passport numbers

You can also create custom Sensitive Information Types for organization-specific data by defining a custom detection pattern for it.

###### Sensitivity Labels
These classify information according to its confidentiality.
- Public
- Internal
- Confidential
- Highly Confidential

A sensitivity label can also apply protection, such as encryption or access restrictions, depending on its configuration.

###### Retention Labels
These establish how long documents must be retained and what happens when their retention period expires.

For example, a finalized annual budget report might need to be retained for seven years, subject to the organization's legal and regulatory requirements.


> An important distinction: Data Explorer is primarily an investigation and visibility experience. It doesn't independently create the classification rules or enforce DLP policies. Those are configured separately.
> 
> Data Explorer doesn't automatically prevent a user from downloading or sharing a sensitive document. That requires appropriate protection and enforcement mechanisms, such as sensitivity-label protection and DLP policies.


## Data Explorer vs Content Explorer vs Activity Explorer

| Tool              | Purpose                                                    | Example                                           |
| ----------------- | ---------------------------------------------------------- | ------------------------------------------------- |
| Data Explorer     | Explore classified items and their contents                | Where are bank account numbers stored?            |
| Content Explorer  | Explore indexed sensitive content and labeled items        | Which documents contain confidential information? |
| Activity Explorer | Investigate historical activities involving sensitive data | Who shared or changed a confidential document?    |


## Limitations 

| Limitation                | Why it matters                                                                                |
| ------------------------- | --------------------------------------------------------------------------------------------- |
| Classification dependency | Data Explorer is only useful when content has been classified or labeled.                     |
| Permission sensitivity    | Content Viewer can inspect information beyond normal item permissions.                        |
| Label visibility          | Encrypted sensitivity labels aren't surfaced in Content Explorer for SharePoint and OneDrive. |

## References
1. [Get started with Data Explorer](https://learn.microsoft.com/en-us/purview/data-classification-data-explorer?utm_source=chatgpt.com) 
2. [Get started with Activity Explorer](https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer?utm_source=chatgpt.com) 
3. [Microsoft Purview Information Protection](https://learn.microsoft.com/en-us/purview/information-protection?utm_source=chatgpt.com) 
4. [Use Microsoft Purview to protect Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/governance/microsoft-purview-fabric?utm_source=chatgpt.com) 

## Related Topics
[[Data Loss Prevention (DLP)]]
[[Microsoft Purview]]
[[Purview Sensitivity Labels]]
