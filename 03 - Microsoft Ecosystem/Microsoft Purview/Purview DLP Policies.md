**Once we identify sensitive information, how do we prevent users from accidentally or intentionally exposing it?**

## Overview - What problem does DLP solve?
an employee working on your Budget Management application downloads a client's confidential budget spreadsheet.

The spreadsheet contains Department-wise expenditure, Vendor payment information, Bank account numbers etc.

The employee accidentally uploads that spreadsheet to an external sharing platform or sends it to an unauthorized recipient.

Existing application roles might prevent unauthorized users from accessing the dashboard, but they don't prevent someone with legitimate access from sharing sensitive information through other channels.

**This is the problem DLP addresses.**

Microsoft Purview DLP allows organizations to define policies that identify sensitive information and take protective actions when users attempt activities that violate organizational rules.

These actions can include:
- Showing users a policy notification.
- Warning users and requiring justification.
- Blocking certain sharing or transfer activities.
- Sending alerts to administrators.
- Recording incidents for investigation.

## How a DLP policy works
A DLP policy is essentially a set of rules that tells Microsoft Purview:

**Where to look:** Which applications, services, devices or workspaces should be monitored?
    
**What to look for:** Which sensitive information types or sensitivity labels should be detected?
    
**When to take action:** Under what conditions should the policy trigger?
    
**What action to take:** Should the user be warned, the activity blocked, or an administrator alerted?


**Policy generally consists of three main components.**

| **Where should the policy apply?**                                                                                                    | **What should trigger the policy?**                                                                                                                            | **What should happen when a match occurs?**                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SharePoint<br>    <br>OneDrive<br>    <br>Exchange<br>  <br>Microsoft Teams<br>    <br>Windows devices<br>    <br>Fabric and Power BI | Credit card numbers<br>    <br>Bank account numbers<br>    <br>Confidential sensitivity labels<br>    <br>External sharing<br>    <br>Specific users or groups | Notify users.<br>    <br>Block or restrict access where supported.<br>    <br>Generate administrator alerts.<br>    <br>Record the activity for investigation. |
> If a user attempts to share a Confidential budget document with someone outside the organization, block external access and notify the security team.


## DLP policy actions

For Microsoft 365 services such as SharePoint and OneDrive:

| Action             | What it does                                                                      |
| ------------------ | --------------------------------------------------------------------------------- |
| Policy Tip         | Warns users that their content violates a policy                                  |
| Block sharing      | Prevents unauthorized external access                                             |
| Override           | Allows an authorized user to override a warning with justification, if configured |
| Incident Alert     | Notifies administrators of policy matches                                         |
| Email notification | Sends notifications to configured recipients                                      |

For Fabric and Power BI, the supported actions are different:

| Action          | What it does                                                            |
| --------------- | ----------------------------------------------------------------------- |
| Policy Tip      | Shows users that a Fabric item has a DLP match                          |
| Alert           | Notifies administrators and configured users                            |
| Restrict access | Restricts access to the flagged item according to the configured policy |
>  DLP match on a semantic model does not automatically mean that every Data Agent response or individual query result will be blocked. We still need your semantic-model permissions and RLS/OLS to enforce user-level data access.


## Steps to Create DLP Policy
**Step 1: Select the policy type**

- **Template:** Start with a predefined policy for a common regulatory or data-protection scenario.
- **Custom:** Build a policy with your own locations, conditions and actions.

**Step 2: Name and describe the policy**

**Step 3: Select Location**
- SharePoint sites
- OneDrive accounts
- Fabric location

**Step 4: Configure Conditions**
Condition 1 AND/OR Condition 2

**Step 5: Configure Actions**
1. Restrict access or encrypt the content.
2. Block external recipients.
3. Enable user notifications.
4. Configure a policy tip.
5. Enable administrator alerts.
6. Configure incident report severity.

**Step 6: Configure Policy Deployment**

| State                    | Behavior                                      |
| ------------------------ | --------------------------------------------- |
| Keep it off              | Policy is inactive                            |
| Simulation mode          | Evaluates matches without enforcing actions   |
| Simulation + policy tips | Evaluates matches and shows users policy tips |
| Turn it on               | Enforces configured actions                   |
**In this order^**

**DLP does not replace your existing security model**
DLP might identify a sensitive Gold-layer table. It doesn't automatically guarantee that Client A cannot query Client B's data. That remains the responsibility of your identity, permission and data-level security


**DLP doesn't directly protect every external source**
Your AWS S3 and Azure Blob buckets are not automatically covered by a SharePoint or Fabric DLP policy.


## Reference
[Learn about DLP](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp?utm_source=chatgpt.com)
[Create and deploy DLP policies](https://learn.microsoft.com/en-us/purview/dlp-create-deploy-policy?utm_source=chatgpt.com)
[Prevent external sharing](https://learn.microsoft.com/en-us/purview/dlp-create-policy-spo-odb-external?utm_source=chatgpt.com)
[DLP for Fabric and Power BI](https://learn.microsoft.com/en-us/purview/dlp-powerbi-get-started?utm_source=chatgpt.com)
[DLP Simulation Mode](https://learn.microsoft.com/en-us/purview/dlp-simulation-mode-learn?utm_source=chatgpt.com)
[DLP Alerts](https://learn.microsoft.com/en-us/purview/dlp-alerts-get-started?utm_source=chatgpt.com)


## Related Topics
[[Data Loss Prevention (DLP)]]
[[Fabric Data Agent]]
[[Purview Data Connectors]]
[[Purview Data Explorer]]
[[Microsoft Purview]]
