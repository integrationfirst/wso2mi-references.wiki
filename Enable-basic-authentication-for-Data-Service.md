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
3. 
# Add user
# Create the security policy
# Enable security for Data Service