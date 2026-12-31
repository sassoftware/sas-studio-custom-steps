*Similar to S3, give me a credential chain based way of connecting to Azure Blob Storage / ADLS. Let me know what I need in my environment vars so that the credential chain works.*

---

-- 1. Install and load the azure extension
INSTALL azure;
LOAD azure;

-- 2. Create a secret using the credential chain provider
CREATE SECRET azure_credentials (
    TYPE AZURE,
    PROVIDER CREDENTIAL_CHAIN,
    ACCOUNT_NAME '<storage_account_name>'
);

-- 3. Query your data via Azure Blob (az://) or Azure Data Lake Storage Gen2 (abfss://)
-- Azure Blob Storage:
SELECT * 
FROM 'az://<container_name>/path/to/data.parquet'
LIMIT 10;

-- Azure Data Lake Storage (ADLS Gen2):
-- SELECT * 
-- FROM 'abfss://<file_system_name>/path/to/data.parquet'
-- LIMIT 10;

## Summary of What the Code Does
Loads the Extension: Automatically installs and loads the azure extension to provide the filesystem abstraction for Azure Blob Storage and Azure Data Lake Storage Gen2 (ADLS Gen2).
Configures Credentials: Uses DuckDB's Secret Manager with PROVIDER CREDENTIAL_CHAIN. The secret resolves authentication tokens dynamically at query time using Azure's DefaultAzureCredential workflow.
Queries Remote Data: Reads directly from Azure using either the az:// / azure:// URI scheme for standard Blob Storage or abfss:// for ADLS Gen2 (hierarchical namespace).

## Environment Variables for the Azure Credential Chain
The credential_chain provider uses the Azure SDK's DefaultAzureCredential mechanism. Depending on which authentication method you wish to use, set the appropriate environment variables:

1. Service Principal with Client Secret (Most Common for Pipelines / Local Dev)
AZURE_TENANT_ID: The Directory (tenant) ID of your Microsoft Entra ID / Azure AD tenant.
AZURE_CLIENT_ID: The Application (client) ID of your registered Service Principal.
AZURE_CLIENT_SECRET: The client secret value generated for your application.

2. Service Principal with Certificate
AZURE_TENANT_ID: The tenant ID.
AZURE_CLIENT_ID: The client ID.
AZURE_CLIENT_CERTIFICATE_PATH: Absolute path to the PEM/PKCS#12 certificate file.

3. Azure Workload Identity (Kubernetes / AKS / GitHub Actions)
AZURE_TENANT_ID: The tenant ID.
AZURE_CLIENT_ID: The client ID.
AZURE_FEDERATED_TOKEN_FILE: Path to the projected OIDC token file.

4. Managed Identity (Azure VMs, AKS, Container Apps, Functions)
No environment variables are required for system-assigned managed identities.
For user-assigned managed identities, specify AZURE_CLIENT_ID to select the specific identity if multiple exist.
5. Azure CLI (az login)
No environment variables needed. Running az login in your terminal will populate local token caches that DuckDB's credential chain can read automatically.
(Optional debugging): Set AZURE_LOG_LEVEL=verbose in your environment to view detailed Azure SDK diagnostic messages.