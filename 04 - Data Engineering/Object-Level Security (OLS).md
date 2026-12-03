---
type: concept
category: data-security
status: learning
tags:
  - data-security
  - data-governance
---

# Definition

Object-Level Security (OLS) restricts access to entire database or semantic model objects such as whole tables or specific columns, based on user roles. Unlike masking or filtering, OLS completely hides restricted objects from unauthorized users, making them appear as if they do not exist in the metadata.

# How It Works

OLS enforces permissions at the metadata and schema layer rather than filtering data values. It controls **structural visibility**. When a user without permission connects to a model or database, restricted tables and columns are omitted from field lists, schemas, and query results (attempting to query them directly returns an error stating the object does not exist).

# Example

An `Employees` table contains general directory info alongside a sensitive `salary` table. With OLS applied to the `salary` table, HR managers can view and query it normally, while analysts cannot see the table in their Power BI field pane or query it via SQL.

# Where Is It Used?

- **SQL Server:** Enforced via standard `GRANT`, `DENY`, and `REVOKE` statements on schemas, tables, or views.
    
- **Power BI / Microsoft Fabric:** Configured in Power BI / Fabric Semantic Models by setting table or column permissions to `None` for specific roles. In Fabric Lakehouses/Warehouses, enforced via T-SQL `DENY` permissions.
    
- **Other relevant platforms:** Snowflake (Role-Based Access Control on tables/views), Databricks Unity Catalog (`GRANT`/`REVOKE` on tables/schemas), and PostgreSQL (`REVOKE ALL ON TABLE`).


# References
- [Microsoft Learn: Object-level security (OLS) with Power BI](https://learn.microsoft.com/en-us/fabric/security/service-admin-object-level-security)
- [Microsoft Learn: SQL granular permissions in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-granular-permissions)
