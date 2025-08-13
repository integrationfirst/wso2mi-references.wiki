# Configure user store
## Disable file-based user store
Add following section into `deployment.toml`
```
[internal_apis.file_user_store]
enable = false
```
## Configure JDBC user store
1. Create the database schema "public"
- Set default schema by execute `SET search_path = public;`
2. Create database structure by execute script `{MI_HOME}/scripts/postgres/postgresql_user.sql`
3. Configure data store
Modify `deployment.toml` to add following configuration
```
[[datasource]]
id = "WSO2CarbonDB"
url= "jdbc:postgresql://postgres:5432/wso2"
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

4. Copy the driver jar `postgresql-42.7.5.jar` to `{MI_HOME}/lib`
5. Restart the wos2mi server to generate the data
# Add user
1. Obtain the JWT token
```
curl --location 'https://localhost:9164/management/login' \
--header 'Authorization: Basic YWRtaW46YWRtaW4='
```
User admin:admin
Note: after this, there is the admin user created in the database table `um_user`
# Create the security policy
# Enable security for Data Service