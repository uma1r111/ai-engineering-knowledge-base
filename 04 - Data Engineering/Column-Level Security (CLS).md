---
type: concept
category: data-security
status: learning
tags:
  - data-security
  - data-governance
---

# Definition

Column-Level Security (CLS) restricts access to specific sensitive columns within a table while allowing users to query the remaining permitted columns in that same table. It protects confidential attributes, such as Personally Identifiable Information (PII), SSNs, or salary figures without blocking access to the rest of the record.

# How It Works

CLS enforces **vertical access control** on a table's schema. Depending on the platform, unauthorized users are either blocked from selecting restricted columns (throwing a permission error if referenced in a `SELECT` statement) or have the column hidden from metadata/visuals while still being able to query non-restricted columns from the table.

# Example

A `Customers` table has columns for `CustomerID`, `Name`, `City`, and `CreditCardNumber`. With CLS applied to `CreditCardNumber`, customer support agents can run `SELECT CustomerID, Name, City FROM Customers`, while only compliance officers can query `CreditCardNumber`.

# Where Is It Used?

- **SQL Server:** Implemented using column-level `GRANT` or `DENY` statements (e.g., `DENY SELECT ON dbo.Customers(CreditCardNumber) TO SupportRole`).
    
- **Power BI / Microsoft Fabric:** Supported natively in Fabric Data Warehouse and SQL Analytics Endpoint via T-SQL column-level `GRANT`/`DENY`. In Power BI / Fabric Semantic Models, column-level restriction is implemented through [[Object-Level Security (OLS)]] set on individual columns.
    
- **Other relevant platforms:** BigQuery (Policy Tags on columns), Snowflake (Column-level Security via Dynamic Data Masking or RBAC views), Databricks Unity Catalog (Column masks / views), and PostgreSQL (`GRANT SELECT (col1, col2) ON table`).


# References
- [Microsoft Learn: Column-level security in Fabric Data Warehousing](https://learn.microsoft.com/en-us/fabric/data-warehouse/column-level-security)
- [Microsoft Learn: Object-level security (OLS) for columns in Power BI](https://learn.microsoft.com/en-us/fabric/security/service-admin-object-level-security)
