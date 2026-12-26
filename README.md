# azure-data-engineering-project
End-to-end Azure data pipeline using ADF, Databricks and Medallion Architecture
# Azure Data Engineering Project

## Technologies
- Azure SQL Database (source)
- Azure Data Factory (ingestion)
- Azure Data Lake Storage Gen2 (Bronze, Silver, Gold)
- Azure Databricks (cleaning and transformation)
- Azure Key Vault (secrets)
- Azure Logic App (email notification)
- Schedule Trigger (automation)

## Data Flow
1. ADF copies data from Azure SQL Database to Bronze layer in Parquet format.
2. Databricks cleans and transforms Bronze data and writes to Silver layer in Delta format.
3. Aggregated, business-ready tables are created in Gold layer for reporting.
