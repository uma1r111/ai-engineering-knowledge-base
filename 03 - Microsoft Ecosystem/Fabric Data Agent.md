---
type: microsoft-product-feature
category: microsoft-fabric
status: learning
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

##### Problems It Solves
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

>In the Imperium Budget Management Project, there were two ways in which I configured data agent. In the main data agent window I connected the semantic model and updated the agent instructions which had info about formatting and output. Then I used semantic model window and used its Prepare for AI option. It automatically understands the semantic model table and relations and I also added example queries in there so that out data agent could reference them before answering queries.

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

##### Governance & Compliance: 
- Enforces downstream [[Microsoft Purview]] sensitivity labels and DLP policies applied to underlying sources, while logging prompt/response interactions for audit and eDiscovery.

##### Semantic model permissions:
- Querying a Power BI Semantic Model through a Fabric Data Agent only requires **Read** permission on that semantic model.
- Build (or Contributor/Member/Admin) permission is only required for authors who modify the model or configure **Prep for AI**.

>For our Imperium Budget Project, we will integrate the Data Agent into our custom web app built using the Rayfin framework. Instead of authenticating queries with a Service Principal, which would execute requests under the app's identity and bypass individual user filtering, we pass each user's delegated Microsoft Entra ID token. To avoid exposing the underlying Lakehouse, we do not assign end users workspace-level roles like Viewer; instead, access is handled via separate item-level permissions (`Read` on the Semantic Model and `Query` on the published Data Agent).

>In Rayfin, we add members by their email and assign them security roles, which populates a `user_access` table inside the Semantic Model. When the Data Agent queries the Semantic Model using the user's delegated token, the Semantic Model engine automatically enforces dynamic Row-Level Security (`USERPRINCIPALNAME()`) against that `user_access` table so each user only sees their authorized budget data.

#### Solving the Workspace / Lakehouse Exposure
If you grant a user the **Viewer** role on a workspace, they automatically get read access to every item in that workspace including your Lakehouse.

Instead, assign **no workspace role** (`None`) to your end users, and use **direct item-level sharing** (via a single Microsoft Entra ID Security Group):

- **Fabric Data Agent:** Share the published agent with the Entra Security Group with default permissions (Query only).
- **Power BI Semantic Model:** Share the semantic model with the same Entra Security Group granting **Read** permission only.
- **Row-Level / Column-Level Security (RLS/CLS):** Define your RLS/CLS rules inside the Semantic Model. Because the users are not workspace Contributors/Admins and have no direct Lakehouse permissions.

## 4. Limitations and Trade-offs
##### Supported Data Sources & Boundaries
- **Structured OneLake sources only:** A single Data Agent can connect to **up to 5 data sources** in any combination from: Power BI Semantic Models, Lakehouses, Data Warehouses, KQL Databases (Eventhouse), Mirrored Databases, and Ontologies.
- **No unstructured files or raw Lakehouse files:** It cannot read `.pdf`, `.docx`, or `.txt` documents
- **Strict same-region requirement:** The Data Agent's workspace and every connected data source's workspace must sit in the **exact same Azure region**.
- **Trade-off (Semantic Model vs. Lakehouse):** Connecting a Semantic Model gives you centralized business logic (DAX measures) and engine-enforced RLS/CLS, whereas connecting a raw Lakehouse/Warehouse gives broader table access but forces the AI to guess join paths and metric formulas unless guided by SQL queries example.

##### Capacity
- **Paid capacity mandatory:** Requires a paid **Microsoft Fabric F2 or higher** SKU (or Power BI Premium **P1+** with Fabric enabled).
- **Consumption & throttling trade-off:** Data Agent token usage is billed as **background capacity activity** against your F-SKU. If heavy conversational usage exhausts your F2/F4 capacity units, Fabric throttles or pauses other workloads (like scheduled pipelines or report refreshes) on that same capacity.

##### Query & Output Limitations
- **Strictly read-only:**** The agent only generates `SELECT` / read queries in SQL, DAX, or KQL. It cannot insert, update, delete data, trigger pipelines, refresh datasets, or run notebooks.
- **25-row × 25-column output cap:** By default (GA behavior), responses are capped at **25 rows and 25 columns**. It is built for targeted analytical answers.
- **Configuration caps:** Agent-level instructions are capped at **15,000 characters**, and few-shot example queries are capped at **100 examples per data source** (note: for Semantic Models, few-shot DAX examples are managed inside the model's Prep for AI experience).

##### Accuracy Considerations
- **Garbage metadata in, wrong queries out:** The LLM relies heavily on table names, column names, descriptions, and explicit relationships. Cryptic column names (`AMT_2`, `GL_CD_X`), missing relationships, or multiple overlapping measures (Gross Revenue vs. Net Revenue) cause the agent to guess and present wrong numbers.
- **Why questions:** The agent excels at descriptive/diagnostic lookups (What happened?", Compare A vs. B"), but cannot perform root-cause analysis (e.g., Why did marketing spend spike in October?).
- **Non-deterministic phrasing sensitivity:** Slightly different wording from two users can trigger different query paths unless key business definitions are in instructions and Prep for AI.

##### Other Product Constraints
- **Locked LLM:** You cannot swap, fine-tune, or bring your own model (BYOM)—Microsoft manages the underlying Azure OpenAI model.
- **chat history:** Stored conversation threads inside the Fabric portal can be cleared during Microsoft backend updates or model upgrades.
- **Purview sensitivity blocks:** If Microsoft Purview [[Data Loss Prevention (DLP)]] policies restrict an asset or mark tables/columns as highly sensitive, the agent may silently omit those fields or fail the query.

## 5. Related Concepts
- [[Column-Level Security (CLS)]]
- [[Row-Level Security (RLS)]]
- [[Object-Level Security (OLS)]] 
- [[Data Loss Prevention (DLP)]]
- [[Microsoft Purview]]

## 6. References
- [Microsoft Learn: Fabric data agent concepts](https://learn.microsoft.com/en-us/fabric/data-science/concept-data-agent)
- [Microsoft Learn: Create a Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/how-to-create-data-agent)
- [Microsoft Learn: Fabric data agent scenario (end-to-end tutorial)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-end-to-end-tutorial) 
- [Microsoft Learn: Use topics in a Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-topics)

