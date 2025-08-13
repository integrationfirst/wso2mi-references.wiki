# Configure user store
## Disable file-based user store
Add following section into `deployment.toml`
```
[internal_apis.file_user_store]
enable = false
```
## Configure JDBC user store
1. Create the database schema "pro"
- Set default schema by execute `SET search_path = pro;`
2. Create database structure by execute script `{MI_HOME}/scripts/postgres/postgresql_user.sql`
3. Configure data store
Modify `deployment.toml` to add following configuration
```
[[datasource]]
id = "WSO2CarbonDB"
url= "jdbc:postgresql://postgres:5432/wso2?search_path=p2p"
username="postgres"
password="postgres"
driver="org.postgresql.Driver"
pool_options.maxActive=50
pool_options.maxWait = 60000
pool_options.testOnBorrow = true

[user_store]
class = "org.wso2.micro.integrator.security.user.core.jdbc.JDBCUserStoreManager"
type = "database"
```
Note: keep the data source id = **WSO2CarbonDB**

# Add user
# Create the security policy
# Enable security for Data Service