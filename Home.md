# Some notes


## How to mount Azure Data Lake Storage Gen2 with ABFS

Links:
* https://docs.databricks.com/en/dbfs/mounts.html#mount-adls-gen2-or-blob-storage-with-abfs
* https://muralikarumuru.github.io/2021-06-21-databricks-mount-adls/

```python
storage_account_name = "..."
container_name = "..."
app_client_id = "..."
app_client_secret_value = "..."
app_tenant_id = "..."

dbutils.fs.mount(
    source = f"abfss://{container_name}@{storage_account_name}.dfs.core.windows.net/",
    mount_point = "/mnt/my_data/",
    extra_configs = {
        "fs.azure.account.auth.type": "OAuth",
        "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
        "fs.azure.account.oauth2.client.id": app_client_id,
        "fs.azure.account.oauth2.client.secret": app_client_secret_value,
        "fs.azure.account.oauth2.client.endpoint": f"https://login.microsoftonline.com/{app_tenant_id}/oauth2/token",
    }
)
```