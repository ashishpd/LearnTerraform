# Q&A: Terraform with Snowflake

## Question 1

What is the official Snowflake provider source in Terraform?

A. `hashicorp/snowflake`
B. `Snowflake-Labs/snowflake`
C. `snowflake/snowflake`
D. `snowflake-computing/snowflake`

**Answer: B**

**Explanation:** The official Snowflake provider is `Snowflake-Labs/snowflake` and is available on the Terraform Registry.

---

## Question 2

Which authentication method is NOT supported by the Snowflake provider?

A. Username and password
B. OAuth access token
C. Key pair authentication
D. API key authentication

**Answer: D**

**Explanation:** The Snowflake provider supports username/password, OAuth tokens, and key pair authentication, but not API key authentication directly (though OAuth can be used with API keys).

---

## Question 3

What is the minimum warehouse size in Snowflake?

A. `TINY`
B. `X-SMALL`
C. `SMALL`
D. `MICRO`

**Answer: B**

**Explanation:** The smallest warehouse size in Snowflake is `X-SMALL`, followed by `SMALL`, `MEDIUM`, `LARGE`, etc.

---

## Question 4

Which attribute controls how long a warehouse waits before suspending?

A. `auto_suspend`
B. `suspend_timeout`
C. `idle_timeout`
D. `suspend_after`

**Answer: A**

**Explanation:** The `auto_suspend` attribute specifies the number of seconds of inactivity after which the warehouse automatically suspends.

---

## Question 5

What is the default data retention time for a Snowflake database?

A. 0 days (no retention)
B. 1 day
C. 7 days
D. 30 days

**Answer: B**

**Explanation:** The default Time Travel retention period for a Snowflake database is 1 day, but it can be set up to 90 days for Enterprise accounts.

---

## Question 6

Which resource creates a Snowflake database?

A. `snowflake_database`
B. `snowflake_schema`
C. `snowflake_warehouse`
D. `snowflake_table`

**Answer: A**

**Explanation:** `snowflake_database` is the resource type for creating databases in Snowflake.

---

## Question 7

What does `is_secure = true` do for a Snowflake view?

A. Encrypts the view data
B. Makes the view definition visible only to authorized users
C. Requires authentication to query
D. Backs up the view automatically

**Answer: B**

**Explanation:** Secure views hide the view definition from users who don't have access, providing an additional layer of security for sensitive logic.

---

## Question 8

Which privilege allows a role to query data from a table?

A. `READ`
B. `SELECT`
C. `QUERY`
D. `ACCESS`

**Answer: B**

**Explanation:** The `SELECT` privilege is required to query (read) data from a table in Snowflake.

---

## Question 9

What is the purpose of a Snowflake stage?

A. To store table data
B. To temporarily store files before loading into tables
C. To manage user sessions
D. To cache query results

**Answer: B**

**Explanation:** A stage is a location where data files are stored (in cloud storage) so they can be loaded into Snowflake tables.

---

## Question 10

Which resource type is used to grant privileges on a Snowflake warehouse?

A. `snowflake_warehouse_grant`
B. `snowflake_grant_warehouse`
C. `snowflake_warehouse_permission`
D. `snowflake_warehouse_access`

**Answer: A**

**Explanation:** `snowflake_warehouse_grant` is the resource type for granting privileges on warehouses.

---

## Question 11

What is the purpose of a Snowflake pipe?

A. To connect databases
B. To continuously load data from a stage into a table
C. To transfer data between warehouses
D. To export data to external systems

**Answer: B**

**Explanation:** A pipe enables continuous, automated data loading from a stage into a Snowflake table, typically used with cloud storage event notifications.

---

## Question 12

Which attribute enables automatic data ingestion for a pipe?

A. `auto_ingest`
B. `auto_load`
C. `continuous_load`
D. `streaming`

**Answer: A**

**Explanation:** Setting `auto_ingest = true` enables automatic data ingestion when new files arrive in the stage location.

---

## Question 13

What is a Snowflake task used for?

A. User management
B. Scheduling SQL statements to run on a schedule
C. Network configuration
D. Storage management

**Answer: B**

**Explanation:** Tasks are used to schedule SQL statements (including stored procedures) to run on a recurring schedule, similar to cron jobs.

---

## Question 14

Which SQL data type is used for semi-structured data in Snowflake?

A. `JSON`
B. `VARIANT`
C. `OBJECT`
D. `STRUCT`

**Answer: B**

**Explanation:** The `VARIANT` data type is used to store semi-structured data (JSON, Avro, ORC, Parquet, or XML) in Snowflake.

---

## Question 15

What is the maximum Time Travel retention period for Enterprise accounts?

A. 7 days
B. 30 days
C. 90 days
D. 365 days

**Answer: C**

**Explanation:** Enterprise and higher editions of Snowflake support up to 90 days of Time Travel retention.

---

## Question 16

Which resource grants a role to a user?

A. `snowflake_user_grant`
B. `snowflake_role_grants`
C. `snowflake_user_role`
D. `snowflake_grant_role`

**Answer: B**

**Explanation:** `snowflake_role_grants` is used to grant roles to users or other roles.

---

## Question 17

What does `is_transient = true` mean for a schema?

A. The schema is temporary
B. The schema has no Time Travel
C. The schema is read-only
D. The schema is encrypted

**Answer: B**

**Explanation:** Transient schemas (and objects) do not have Time Travel or Fail-safe, meaning deleted data cannot be recovered.

---

## Question 18

Which resource type creates a file format in Snowflake?

A. `snowflake_file_format`
B. `snowflake_format`
C. `snowflake_file_type`
D. `snowflake_import_format`

**Answer: A**

**Explanation:** `snowflake_file_format` defines the format options for loading data from files into Snowflake tables.

---

## Question 19

What is the purpose of a storage integration in Snowflake?

A. To connect to external storage systems securely
B. To manage internal storage
C. To backup data
D. To compress data

**Answer: A**

**Explanation:** Storage integrations enable secure access to external cloud storage (S3, Azure Blob, GCS) without embedding credentials in stages.

---

## Question 20

Which privilege is required to create objects in a schema?

A. `CREATE`
B. `USAGE`
C. `OWNERSHIP`
D. `MODIFY`

**Answer: A**

**Explanation:** The `CREATE` privilege on a schema allows creating objects (tables, views, etc.) within that schema.

---

## Question 21

What does `is_managed = true` mean for a schema?

A. Snowflake manages the schema automatically
B. Access is controlled by the schema owner
C. The schema is read-only
D. The schema is backed up automatically

**Answer: B**

**Explanation:** Managed access schemas require the schema owner to grant privileges on objects, providing centralized access control.

---

## Question 22

Which resource type is used to create a stored procedure in Snowflake?

A. `snowflake_procedure`
B. `snowflake_stored_procedure`
C. `snowflake_function`
D. `snowflake_routine`

**Answer: A**

**Explanation:** `snowflake_procedure` creates stored procedures, which can contain multiple SQL statements and control flow logic.

---

## Question 23

What is the difference between a function and a procedure in Snowflake?

A. Functions return values, procedures don't
B. Procedures can contain multiple statements, functions are single expressions
C. Functions are faster
D. There is no difference

**Answer: B**

**Explanation:** Functions are single SQL expressions that return a value, while procedures can contain multiple statements, control flow, and error handling.

---

## Question 24

Which environment variable sets the Snowflake account?

A. `SNOWFLAKE_ACCOUNT`
B. `TF_VAR_snowflake_account`
C. `SNOWFLAKE_ACCOUNT_NAME`
D. Both A and B

**Answer: A**

**Explanation:** The Snowflake provider recognizes `SNOWFLAKE_ACCOUNT` as an environment variable for the account name.

---

## Question 25

What is the recommended approach for managing Snowflake resources across environments?

A. Use workspaces
B. Use separate directories with modules
C. Use different provider configurations
D. All of the above

**Answer: D**

**Explanation:** All approaches can work. Separate directories with modules are often recommended for production environments to ensure complete isolation.

---

## Question 26

Which privilege allows a role to modify data in a table?

A. `UPDATE`
B. `MODIFY`
C. `INSERT`
D. `WRITE`

**Answer: A**

**Explanation:** The `UPDATE` privilege allows modifying existing rows in a table. `INSERT` is a separate privilege for adding new rows.

---

## Question 27

What does `auto_resume = true` do for a warehouse?

A. Automatically resumes the warehouse when queries are submitted
B. Automatically resumes after a fixed time
C. Prevents the warehouse from suspending
D. Automatically scales the warehouse

**Answer: A**

**Explanation:** When `auto_resume = true`, the warehouse automatically resumes from a suspended state when a query is submitted that requires it.

---

## Question 28

Which resource type grants privileges on a database?

A. `snowflake_database_grant`
B. `snowflake_grant_database`
C. `snowflake_database_permission`
D. `snowflake_database_access`

**Answer: A**

**Explanation:** `snowflake_database_grant` is used to grant privileges (like USAGE, CREATE SCHEMA, etc.) on a database.

---

## Question 29

What is the purpose of `initially_suspended = true` for a warehouse?

A. To prevent the warehouse from starting
B. To start the warehouse in a suspended state
C. To disable the warehouse
D. To pause the warehouse immediately

**Answer: B**

**Explanation:** `initially_suspended = true` means the warehouse starts in a suspended state and will only resume when needed (if `auto_resume = true`) or when manually resumed.

---

## Question 30

Which data source gets the current Snowflake account information?

A. `snowflake_current_account`
B. `snowflake_account`
C. `snowflake_account_info`
D. `snowflake_get_account`

**Answer: A**

**Explanation:** `snowflake_current_account` is a data source that retrieves information about the current Snowflake account.

