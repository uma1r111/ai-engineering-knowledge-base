
## Overview - what problem does it solve?
Information Protection helps an organization discover, classify, label and protect sensitive information.

Imagine your application stores these documents:
- Q3_Budget_Report.xlsx
- Employee_Salaries.xlsx
- Client_Contract.pdf
- Public_Company_Profile.docx

All four documents shouldn't necessarily have the same level of protection.
You could classify them as:

|Document|Sensitivity label|
|---|---|
|Public company profile|Public|
|General budget report|Internal|
|Client contract|Confidential|
|Employee salaries|Highly Confidential|

The  idea is that a sensitivity label is more than a tag. Depending on its configuration, it can apply protection such as:

- **Visual markings:** Headers, footers and watermarks.
- **Encryption:** Restrict who can open the document.
- **Access restrictions:** Limit what authorized users can do with protected content.


## Ways to apply sensitivity labels
##### 1. Manual labeling
A user opens a document in Word or Excel and selects a sensitivity label.
Example: A finance employee marks a salary spreadsheet as Highly Confidential.

##### 2. Automatic Labeling
Purview identifies content matching configured conditions and applies a label automatically.
Example: A document containing specific financial identifiers receives a Confidential label.

##### 3. User Recommended Labeling
Purview detects sensitive content and recommends a label. The user reviews and accepts or changes it.


## Configuration

##### Stage A — Create sensitivity labels

In the Microsoft Purview portal:

1. Select Create a label.
2. Give it a name and description.
3. Select the scope: files/emails, groups/sites, or other supported items.
4. Review and create the label.

| Label               | Purpose                                    | Example protection                    |
| ------------------- | ------------------------------------------ | ------------------------------------- |
| Public              | Approved for public distribution           | No restrictions                       |
| General             | Routine internal information               | Internal-use marking                  |
| Confidential        | Sensitive business information             | Encryption and restricted access      |
| Highly Confidential | Critical financial or personal information | Encryption for specific people/groups |

##### Stage B — Publish the labels

Creating a label doesn't automatically make it available to everyone.

1. Create a label policy.
2. Select which users and groups receive the labels.
3. Configure default labeling and mandatory labeling if appropriate.
4. Configure whether users need justification to lower or remove a label.


## References
[Deploy an Information Protection solution](https://learn.microsoft.com/en-us/purview/information-protection-solution?tabs=phase-one&view=o365-worldwide&utm_source=chatgpt.com)
[Learn about sensitivity labels](https://learn.microsoft.com/en-us/microsoft-365/compliance/sensitivity-labels?view=o365-worldwide&utm_source=chatgpt.com)
[Use Microsoft Purview to protect Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/governance/microsoft-purview-fabric?country=us&culture=en-us&utm_source=chatgpt.com)

## Related Topics
[[Purview DLP Policies]]
[[Microsoft Purview]]
[[Purview Sensitivity Labels]]
