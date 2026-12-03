---
type: microsoft-product-feature
status: learning
category: microsoft-fabric
tags:
  - microsoft-fabric
  - data-agent
  - conversational-analytics
---

  
# Fabric Data Agent
> A conversational AI capability in Microsoft Fabric that allows users to ask natural-language questions about enterprise data and receive data-driven answers.

## 1. Overview

Fabric Data Agent enables users to interact with organizational data using natural language instead of manually writing SQL, DAX, or KQL queries.

It connects to supported Fabric data sources and uses AI to interpret questions, generate appropriate queries, and return understandable answers.

### Problems It Solves
- Business users may not know SQL, DAX, or KQL.
- Finding insights often requires technical assistance.
- Users need a conversational interface to explore enterprise data.
- Data access must remain governed by existing permissions.

## 2. Configuration
- Create a Fabric Data Agent.
- Select supported data sources.
- Configure data source instructions.
- Configure agent-level instructions.
- Add examples and guidance.
- Test with natural-language questions.

*In the Imperium Budget Management Project, there were two ways in which I configured data agent. In the main data agent window I connected the semantic model and updated the agent instructions which had info about formatting and output. Then I used semantic model window and used its Prepare for AI option. It automatically understands the semantic model table and relations and I also added example queries in there so that out data agent could reference them before answering queries*  

## 3. Security and Permissions
##### Microsoft Entra-ID:
- Every interaction relies on Microsoft Entra ID using delegated user authentication (On-Behalf-Of).
- Fabric does not know who the end user is. The request is authenticated purely as the SPN's app identity, so the end user's own workspace role (Viewer, Contributor, etc.) and their individual RLS/CLS/OLS rules are completely ignored.
- The SPN's permissions become the ceiling. Whatever workspace role or item permissions you granted to that SPN apply to every single query sent through it.
- If the SPN has Contributor/Member/Admin on the workspace, it bypasses all RLS/CLS—meaning any end user querying through that app gets full, unfiltered access to the data.

##### User-level data permissions:
- agent executes queries under the user's delegated token, it automatically honors existing granular security rules defined on the source, [[Row-Level Security (RLS)]], [[Column-Level Security (CLS)]], and [[Object-Level Security (OLS)]].
- if an OLS-restricted user asks about a hidden column, the agent behaves as if that column does not exist in the schema.
- users in Admin, Member, or Contributor roles on a workspace bypass RLS/CLS on items inside that workspace, so business consumers should only hold **Viewer** roles.
##### Data access boundaries:
- **Sharing a Data Agent** does not grant access to the underlying data. If a user has permission to chat with the agent but lacks read permissions on the connected Lakehouse or Semantic Model, queries will fail or return empty results.
- **Agent sharing tiers** control configuration access, not data access:
    - _Default (no extra permissions):_ Users can only query the published version; instructions and schema configs remain hidden.
    - _View details:_ Users can inspect instructions, example queries, and draft versions, but cannot modify them.
    - _Edit and view details:_ Full authoring access to modify instructions, tables, and example queries.
##### Semantic model permissions:
- Querying a Power BI Semantic Model through a Fabric Data Agent only requires **Read** permission on that semantic model.
- Build (or Contributor/Member/Admin) permission is only required for authors who modify the model or configure **Prep for AI**.

*For our Imperium Budget Project, we will integrate data agent to our fabric app built using rayfin framework. We are not using Service Principal for security access but rather than workspace level roles. The issue is that if we give viewer role, our lakehouse can also be accessed so our roles will be separate - different for dashboard and different for data agent.* 

#### Solving the Workspace / Lakehouse Exposure
If you grant a user the **Viewer** role on a workspace, they automatically get read access to every item in that workspace including your Lakehouse.

Instead, assign **no workspace role** (`None`) to your end users, and use **direct item-level sharing** (via a single Microsoft Entra ID Security Group):

- **Fabric Data Agent:** Share the published agent with the Entra Security Group with default permissions (Query only).
- **Power BI Semantic Model:** Share the semantic model with the same Entra Security Group granting **Read** permission only.
- **Row-Level / Column-Level Security (RLS/CLS):** Define your RLS/CLS rules inside the Semantic Model. Because the users are not workspace Contributors/Admins and have no direct Lakehouse permissions.

## 4. Limitations and Trade-offs
*Document supported source types, capacity requirements, query limitations, accuracy considerations, and other product constraints*

## 5. Related Concepts
- [[Column-Level Security (CLS)]]
- [[Power BI Semantic Model]]
- [[Row-Level Security (RLS)]]
- [[Object-Level Security (OLS)]] 

## 6. References
- [Microsoft Learn: Fabric data agent concepts](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)
- [Microsoft Learn: Create a Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)

