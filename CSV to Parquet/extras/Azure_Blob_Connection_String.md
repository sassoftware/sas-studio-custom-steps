What if I have only a connection string? What do I do?

-- 1. Install and load the azure extension
INSTALL azure;
LOAD azure;

-- 2. Create a secret using the connection string
CREATE SECRET azure_conn_str (
    TYPE AZURE,
    CONNECTION_STRING 'DefaultEndpointsProtocol=https;AccountName=<storage_account_name>;AccountKey=<account_key>;EndpointSuffix=core.windows.net'
);

-- 3. Query your files directly via Blob (az://) or ADLS Gen2 (abfss://)
SELECT * 
FROM 'az://<container_name>/path/to/data.parquet'
LIMIT 10;
Summary of What the Code Does
Loads the Extension: Installs and loads DuckDB's official azure extension to provide the Azure filesystem protocol handlers (az://, azure://, and abfss://).
Configures Authentication via Secret: Uses DuckDB's default CONFIG secret provider with the CONNECTION_STRING parameter. DuckDB automatically parses the endpoint, account name, and shared key / SAS token directly from the connection string. You do not need to specify ACCOUNT_NAME separately when providing a full connection string.
Queries Remote Data: Reads directly from Azure Blob Storage or ADLS Gen2 using remote file paths.
Alternative: Scoping Multiple Connection Strings
If you have multiple storage accounts and different connection strings, you can use the SCOPE property to ensure DuckDB uses the right connection string for specific containers or accounts:

CREATE SECRET secret_acct1 (
    TYPE AZURE,
    CONNECTION_STRING '<connection_string_1>',
    SCOPE 'az://container1/'
);

CREATE SECRET secret_acct2 (
    TYPE AZURE,
    CONNECTION_STRING '<connection_string_2>',
    SCOPE 'az://container2/'
);
(Note: When using SCOPE, ensure it includes a trailing slash /).


And, do I need to mention CHAIN 'env' or is it automatically understood?

No, you do not need to specify CHAIN 'env'. It is automatically understood.

When you create a secret with PROVIDER CREDENTIAL_CHAIN without specifying a CHAIN parameter, DuckDB uses default as the chain:

Default behavior (default): DuckDB invokes the Azure SDK's DefaultAzureCredential. DefaultAzureCredential checks environment variables (AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_CLIENT_SECRET, etc.) first before falling back to Workload Identity, Managed Identity, or the Azure CLI.
Therefore, setting environment variables will work out-of-the-box without extra keywords.
When should you specify CHAIN 'env'?
You only need to explicitly mention CHAIN 'env' if you want to strictly enforce environment variable authentication:

Faster resolution: It immediately skips checks for Azure CLI or Managed Identity tokens if the environment variables are invalid or missing, failing fast instead of attempting fallbacks.
Strict security / Isolation: In environments where multiple credentials might exist (e.g., a local machine with both active az login sessions and environment variables, or a VM with Managed Identity), setting CHAIN 'env' ensures DuckDB strictly ignores all other mechanisms and uses only environment variables.
Example (Only if you want strict enforcement):
CREATE SECRET azure_credentials (
    TYPE AZURE,
    PROVIDER CREDENTIAL_CHAIN,
    CHAIN 'env'
);

In the credential chain example, do I HAVE to have the storage account name when creating a secret?

No, you do not have to specify ACCOUNT_NAME, provided you use fully qualified paths when referencing your files.

Here is how DuckDB handles it:

1. When ACCOUNT_NAME is Optional (Fully Qualified Paths)
If your queries use the full endpoint domain in the URI, DuckDB extracts the storage account name directly from the URL. In that scenario, ACCOUNT_NAME can be completely omitted from the secret definition:

-- Secret created without ACCOUNT_NAME
CREATE SECRET azure_credentials (
    TYPE AZURE,
    PROVIDER CREDENTIAL_CHAIN
);

-- Query using fully qualified Blob path:
SELECT * 
FROM 'az://<storage_account>.blob.core.windows.net/<container>/path/to/file.parquet';

-- Query using fully qualified ADLS Gen2 path:
SELECT * 
FROM 'abfss://<storage_account>.dfs.core.windows.net/<filesystem>/path/to/file.parquet';
You can also attach a SCOPE parameter to target a specific account URL pattern rather than setting ACCOUNT_NAME:

CREATE SECRET azure_credentials (
    TYPE AZURE,
    PROVIDER CREDENTIAL_CHAIN,
    SCOPE 'az://<storage_account>.blob.core.windows.net/'
);
2. When ACCOUNT_NAME is Required (Short Paths)
If you prefer shorthand URIs that only specify the container name:

az://<container_name>/path/to/file.parquet
abfss://<filesystem>/path/to/file.parquet
DuckDB has no way of knowing which storage account the container belongs to. In this case, ACCOUNT_NAME must be declared in the secret definition.

