**DSPM helps an organization understand where its sensitive data is, how it is being used, who can access it, and where security risks or exposure exist.**

## Overview - what problem does DSPM solve?

Imagine your organization has:
- Thousands of documents in SharePoint.
- Financial information in Fabric.
- Sensitive data in OneDrive.
- Employees sharing files externally.
- AI agents accessing internal business information.

The challenge is that having these individual security controls doesn't automatically give administrators a complete picture of the organization's data security.

For example:
- You have Confidential sensitivity labels, but many files are still unlabeled.
- You have DLP policies, but some sensitive locations aren't covered.
- You have SharePoint permissions, but some documents are accessible to too many people.

DSPM helps bring these signals together so security teams can understand and address the risks.


## How DSPM works
DSPM as a security posture management layer sits above the individual security solutions.

![[image_6_dspm.png]]

workflow is:
1. Discover sensitive data and relevant assets.
2. Assess how exposed or inadequately protected they are.
3. Monitor activity, policy coverage and changes in risk.
4. Recommend or initiate remediation using relevant Purview controls.


## Data Security Objectives
Instead of asking an administrator to configure five separate Purview solutions, DSPM groups the relevant tools around a security objective.

For example, suppose  organization wants to prevent employees from exposing confidential information.

DSPM can guide the administrator through:
1. Discovering sensitive documents.
2. Identifying oversharing.
3. Reviewing label coverage.
4. Configuring DLP policies.
5. Investigating suspicious activity.

## AI Observability
Consider these examples:
- An employee pastes confidential financial information into an external AI application.
- An AI agent retrieves documents that the user shouldn't be able to access.
- An agent exposes sensitive information in its response.
- An employee uses an unapproved AI tool to process company data.

AI Observability in DSPM helps security teams understand AI application and agent usage and identify relevant data-security risks.

### **Example: AI agent accessing sensitive data**

Suppose your organization deploys an internal financial AI agent.

The agent has access to client financial reports and answers employees' questions.

Security administrators want to know:

- Which agents are being used?
- What sensitive information do they interact with?
- Are there risky access or sharing patterns?
- Are appropriate policies in place?

AI Observability helps provide this visibility for supported and discovered agents.

## References
[Learn about Microsoft Purview DSPM](https://learn.microsoft.com/en-us/purview/data-security-posture-management-learn-about?utm_source=chatgpt.com)
[Deploy and use DSPM](https://learn.microsoft.com/en-us/purview/deploymentmodels/depmod-dspm-intro?utm_source=chatgpt.com)
[What is Data Security Posture Management?](https://www.microsoft.com/en-us/security/business/security-101/what-is-data-security-posture-management-dspm?utm_source=chatgpt.com)
[Microsoft Learn — DSPM learning path](https://learn.microsoft.com/en-us/training/paths/purview-data-security-posture-management/?utm_source=chatgpt.com)

## Related Topics
[[Microsoft Purview]]
[[Purview DLP Policies]]
[[Purview Sensitivity Labels]]
[[Purview Information Protection]]
[[Fabric Data Agent]]


