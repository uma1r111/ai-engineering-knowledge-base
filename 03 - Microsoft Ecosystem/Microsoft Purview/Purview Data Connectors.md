**My existing Fabric data connectors and Microsoft Purview data connectors serve different purposes.**

- My Fabric connectors bring client data into Lakehouse.
- Purview connectors help discover, scan, catalogue, classify and govern data across supported sources.

## What are Microsoft Purview Data Connectors ?
Microsoft Purview provides connectors to connect supported data sources to its governance and compliance capabilities.

In the data governance context, a connector can allow Purview to:

1. Connect to an existing data source.
2. Scan its metadata and, where supported, inspect data.
3. Discover databases, tables, files and other assets.
4. Identify potentially sensitive information.
5. Build a searchable inventory of data assets.
6. Help establish data lineage and governance relationships, depending on the source and connector.

> Suppose Client A uploads an Excel budget file to SharePoint.
   Your Fabric pipeline ingests that file into Bronze, Silver and Gold.
   Separately, a suitable Purview integration could help discover and classify the source or resulting data assets.
   That gives you two complementary processes: **data movement and data governance**.


## Two types of Purview Data Connectors
1. **Data Map source connectors:** Used for discovering, scanning and cataloguing data assets.
   Examples: S3, Blob, Fabric, Snowflake

2. **Microsoft 365 compliance Data Connectors:** Used to import communication and business data into Microsoft 365 so that supported Purview compliance solutions can govern it. 
   Examples: Bloomberg messages, Third-party messaging platforms


## How would the connectors work technically ?
**Example: Client A uploads budget data to AWS S3**
Your current implementation:
![[image_2_current_pipeline.png|681]]

Introduce Purview.
![[image_3_governance_pipeline.png]]


## How does Purview authenticate with AWS ? 
Purview's documented Amazon S3 scanning process:

1. Create an AWS IAM role.
2. Configure a trust relationship with Microsoft's scanning account.
3. Configure an External ID.
4. Grant the required read-only S3 permissions.
5. Register an AWS Role ARN as a credential in Purview.
6. Configure and execute a scan.

For encrypted S3 buckets, additional KMS permissions may be required.

## How does Purview authenticate with Blob ?
Purview has a native Azure Blob Storage scanning connector.

1. Register the Blob Storage account.
2. Configure authentication, preferably using a supported managed identity approach.
3. Grant the scanner the required storage permissions.
4. Configure the scan scope.
5. Execute a scan.
6. Review the discovered assets and classification results.

## Implement this in practice
1. **Register the data source**
    Give Purview the source details, such as the storage account or S3 bucket, and organize it under the appropriate collection.
    
2. **Configure authentication**
    Create the appropriate credentials and grant the scanner the minimum required permissions.
    
3. **Configure the integration runtime**
    Select the appropriate scanning runtime depending on the source.
    
4. **Create a scan**
    Choose the source, authentication method, scope and scan configuration.
    
5. **Run the scan**
    Purview extracts supported metadata and performs applicable classification.
    
6. **Review the results**
    Explore the assets, classifications and available lineage.

## Related Topics
[[Data Loss Prevention (DLP)]]
[[Microsoft Purview]]
[[Purview Sensitivity Labels]]
