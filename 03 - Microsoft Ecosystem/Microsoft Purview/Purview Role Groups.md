
## What are Purview Role Groups ?
Purview has a role-based access control (RBAC) system.
It allows an organization to decide who can **administer, configure, monitor and access different Purview capabilities.**

For example, imagine your Budget Management application has three internal teams:

- Data Engineering team: Responsible for ingestion, Fabric pipelines and data transformations.
    
- Security and Compliance team: Responsible for data protection, sensitivity labels and DLP policies.
    
- Governance team: Responsible for data discovery, cataloguing, classification and lineage.
    

We don't want every engineer to have permission to modify security policies, or every compliance employee to have access to administer your data pipelines.

**User / Security Group:** The person or group receiving permissions.
**Role Group:** A collection of permissions designed for a particular responsibility.
**Individual Roles / Permissions:** The specific operations a member can perform, such as creating DLP policies, managing sensitivity labels or investigating alerts.

>You add an employee to the `Information Protection Admins` role group.
   That employee receives the permissions associated with that group, including the ability to create and manage DLP policies and sensitivity labels.

## Important Purview role groups:

**Organization-wide administration:**

| Role group                    | Purpose                                        |
| ----------------------------- | ---------------------------------------------- |
| Organization Management       | Broad administrative management across Purview |
| Compliance Administrator      | Manage compliance-related solutions            |
| Compliance Data Administrator | Manage compliance data-related capabilities    |

**Information protection and DLP**

| Role group                           | Purpose                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------ |
| Information Protection Admins        | Create and manage DLP policies, sensitivity labels and classification configurations |
| Information Protection Analysts      | Investigate DLP alerts and review activity                                           |
| Information Protection Investigators | Investigate alerts and examine relevant content                                      |

**Data governance**

| Role group                 | Purpose                                        |
| -------------------------- | ---------------------------------------------- |
| Purview Administrators     | Manage governance domains and role assignments |
| Data Source Administrators | Manage data sources and scans                  |
| Data Governance            | Access data governance capabilities            |

![[image_1_roles.png]]

## Related Topics
[[Data Loss Prevention (DLP)]]
[[Microsoft Purview]]