
## Overview - what problem do sensitivity labels solve ?
You might have:
- General budget reports.
- Client financial statements.
- Employee salary information.
- Internal audit reports.
- Confidential contracts.

Without classification, users may not understand how sensitive each document is or what protection it requires.

Sensitivity labels provide a standardized way to classify this information.

| Label               | Meaning                        | Example                               |
| ------------------- | ------------------------------ | ------------------------------------- |
| Public              | Approved for public access     | Published company information         |
| General             | Routine internal information   | Internal operational reports          |
| Confidential        | Sensitive business information | Client budget reports                 |
| Highly Confidential | Highly sensitive information   | Salary and personal financial records |

These labels can be used to:
- Communicate the sensitivity of information.
- Apply encryption and access restrictions.
- Add headers, footers and watermarks.


## How sensitivity labels are structured
A sensitivity label has two important parts:
- **Classification:** The label name and description tell users how sensitive the information is.
- **Protection settings:** The configuration determines what happens when the label is applied.

**Example label: Confidential**
**Confidential**

**Classification**
- Name: Confidential
- Description: Business information intended only for authorized employees and clients.

**Protection settings**
- Encryption: Enabled, if required.
- Access: Approved users or groups.
- Content marking: Confidential watermark.
- External access: Restricted where supported.

##### Modern label scheme - label groups and Parent
Microsoft's modern label scheme uses label groups to organize labels. These groups are organizational structures rather than parent labels that users apply to content.

Parent and Sub-levels                                                    label groups
```
Confidential                                         Business Information
    ├── Finance                                              ├── Public
    ├── Human Resources                                      ├── General 
    └── Client Data                                          └── Confidential

Highly Confidential                                  Restricted Information
    ├── Executive                                            ├── Highly Confidential
    └── Restricted Financial                                 └── Restricted Financial
```


## Configuring a sensitivity label

#### 1. Define the label scope
The scope determines which types of content the label can apply to like files, emails, meetings..

#### 2. Configure protection settings
###### Encryption
Encryption can restrict access to the content itself, even after a document is downloaded or shared.
can configure:
- Which users or groups can access it.
- What usage rights they receive.
- Whether access expires, where supported.

###### Content marking
You can add:
- Headers.
- Footers.
- Watermarks.
Example: A Confidential watermark appears on every printed page of a financial statement.

###### Groups and sites
For supported Microsoft 365 groups and SharePoint sites, labels can control:
- Site privacy.
- External user access.
- External sharing.

#### 3. Publish the label
Creating a label does not automatically make it available to users
You must create a **label publishing policy**:
1. Go to Information Protection → Publishing policies.
2. Select Publish label.
3. Choose the labels you want to publish.
4. Select the users or groups who should receive them.
5. Review and submit.

Once published, the labels become available to the targeted users in supported applications.


## How users apply sensitivity labels

#### Manual labeling
an employee opens an Excel budget report.
They select:
**Home → Sensitivity → Confidential**
The label is applied to the document.
If encryption is configured, the corresponding protection settings are enforced.

#### Default labeling
You can configure a default label so that supported content receives a classification automatically when users create or edit it.

For example: New internal documents receive General.

#### Mandatory labeling
You can require users to apply a sensitivity label before saving supported content.
For example, a user cannot save a new financial document without selecting a label.
This is useful in environments where classification is compulsory.


## Automatic sensitivity labeling
Instead of relying entirely on employees to classify documents, Purview can identify sensitive content and apply a label automatically.

#### How does automatic labeling work?
A user uploads an Excel file containing employee salary information.
Purview can inspect the content using configured detection conditions, such as:
- Sensitive Information Types (SITs).
- Keywords.
- Patterns and supporting evidence.
- Other supported classification conditions.

![[image_5_sensitivity_label.png]]


#### 5.2 Automatic labeling vs. recommended labeling
These are two different approaches.

|Feature|Recommended labeling|Automatic labeling|
|---|---|---|
|Who applies the label?|User|Purview|
|User confirmation|Yes|Not required after enforcement|
|Typical experience|Policy tip in Office|Background labeling|
|Best use|Gradual adoption|Consistent enforcement|

For example:

**Recommended:** A user receives a message saying, "This document appears to contain sensitive financial information. Apply Confidential?"

**Automatic:** Purview detects the configured condition and applies Confidential without waiting for the user.


## Sensitivity label inheritance and propagation
Microsoft Fabric supports sensitivity-label inheritance and propagation across supported items.

#### Downstream inheritance
Suppose you have a labeled Fabric item, and other items depend on it.
When a sensitivity label is applied to an item, it can propagate to dependent downstream items.

Lakehouse (Confidential) → Notebook (Confidential) → Semantic Model (Confidential)

#### Inheritance from data sources
This is a particularly important distinction.

If a Power BI semantic model connects to sensitivity-labeled data in a supported data source, it can inherit that source's label.

#### What happens when labels propagate?
For example:
1. You apply Confidential to your Bronze Lakehouse.
2. A notebook connected to that Lakehouse through a supported Fabric relationship can inherit Confidential.
3. Supported downstream items can inherit the classification.
4. A semantic model connected to labeled data may inherit a more restrictive label under the supported data-source inheritance scenarios.


## Does a sensitivity label protect your Data Agent?
A Confidential label on a semantic model helps classify that item and supports protection in applicable scenarios. But it does not automatically guarantee that every Data Agent response is encrypted or that users cannot query another client's data.

Your existing controls remain essential:
- Rayfin application roles.
- Backend authorization.
- Fabric item-level permissions.
- Semantic-model RLS/OLS.
- Data Agent query permissions.

## References
[Learn about sensitivity labels](https://learn.microsoft.com/en-us/microsoft-365/compliance/sensitivity-labels?view=o365-worldwide&utm_source=chatgpt.com)
[Create and publish sensitivity labels](https://learn.microsoft.com/en-us/purview/create-sensitivity-labels?utm_source=chatgpt.com)
[Automatically apply sensitivity labels](https://learn.microsoft.com/en-us/purview/apply-sensitivity-label-automatically?WT.mc_id=EM-MVP-4028970&utm_source=chatgpt.com)
[Sensitivity labels for SharePoint and OneDrive files](https://learn.microsoft.com/en-us/purview/sensitivity-labels-sharepoint-onedrive-files?utm_source=chatgpt.com)

## Related Topics
[[Microsoft Purview]]
[[Purview Role Groups]]
[[Purview DLP Policies]]
[[Fabric Data Agent]]


