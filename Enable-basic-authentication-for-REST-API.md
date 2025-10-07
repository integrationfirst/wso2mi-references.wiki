# Configure the deployment.toml
Must configure the JDBC data source, becasue the file user store is only used for `Management API` only
```toml

[internal_apis.file_user_store]
enable = false

[user_store]
class = "org.wso2.micro.integrator.security.user.core.jdbc.JDBCUserStoreManager"
type = "database"

[[datasource]]
id = "WSO2CarbonDB"
url= "jdbc:postgresql://localhost:5432/wso2db"
username="postgres"
password="postgres"
driver="org.postgresql.Driver"
pool_options.maxActive=50
pool_options.maxWait = 60000
pool_options.testOnBorrow = true
```

# Execute the SQL to create table
Execute the script `/dbscripts/postgres/postgresql_user.sql` to create the table structure for user management

# Start the WSO2MI