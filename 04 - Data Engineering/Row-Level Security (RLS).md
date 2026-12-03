---
type: concept
category: data-security
status: learning
tags:
  - data-security
  - data-governance
---

# Definition

Row-Level Security (RLS) is a data governance feature that restricts database or semantic model access at the individual row level based on the user's identity or role. Instead of creating separate tables or reports for different users, everyone queries the same dataset while the engine automatically filters out unauthorized rows.

# How It Works

RLS evaluates a boolean filter expression (such as `Region = USERPRINCIPALNAME()` or a role mapping table) every time a query is executed. It restricts **horizontal access**, users can see all permitted columns in a table, but only the specific rows that match their assigned security rules.

# Example

A global `Sales` table contains rows for North America, Europe, and Asia. With RLS configured, a regional manager in **Europe** queries `SELECT * FROM Sales` (or opens a Power BI report) and automatically receives only rows where `Region = 'Europe'`, without knowing rows for other regions exist.

# Where Is It Used?

- **SQL Server:** Implemented using `CREATE SECURITY POLICY` alongside an inline table-valued predicate function (`FILTER` or `BLOCK` predicates).
    
- **Power BI / Microsoft Fabric:** Configured in Power BI Desktop or Fabric Semantic Models using DAX filter expressions assigned to security roles (and mapped to users/groups in the Fabric workspace). 
    
- **Other relevant platforms:** PostgreSQL (`CREATE POLICY`), Snowflake (Row Access Policies), BigQuery (Row-Level Access Policies), and Azure Synapse Analytics.


# References
- [Microsoft Learn: Row-level security (RLS) with Power BI](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security)
- [Microsoft Learn: Row-Level Security in Fabric Data Warehousing](https://learn.microsoft.com/en-us/fabric/data-warehouse/row-level-security)
