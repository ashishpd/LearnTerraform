# Terraform with Snowflake

## Introduction to Snowflake Provider

Snowflake is a cloud-based data platform that provides data warehousing, data lakes, data engineering, data science, and data application development capabilities. Terraform can manage Snowflake resources using the official Snowflake provider.

### Why Use Terraform with Snowflake?

1. **Infrastructure as Code**: Version control your Snowflake infrastructure
2. **Reproducibility**: Create identical Snowflake environments
3. **Automation**: Automate database, schema, and user provisioning
4. **Governance**: Enforce consistent naming and security policies
5. **Multi-Environment Management**: Manage dev, staging, and prod environments

## Snowflake Provider Setup

### Provider Configuration

```hcl
terraform {
  required_providers {
    snowflake = {
      source  = "Snowflake-Labs/snowflake"
      version = "~> 0.90"
    }
  }
}

provider "snowflake" {
  username = var.snowflake_username
  password = var.snowflake_password
  account  = var.snowflake_account
  region   = var.snowflake_region
  role     = var.snowflake_role
}
```

### Authentication Methods

#### 1. Username/Password

```hcl
provider "snowflake" {
  username = "admin"
  password = var.snowflake_password
  account  = "myaccount"
  region   = "us-west-2"
}
```

#### 2. OAuth

```hcl
provider "snowflake" {
  oauth_access_token = var.snowflake_oauth_token
  account            = "myaccount"
  region             = "us-west-2"
}
```

#### 3. Key Pair Authentication

```hcl
provider "snowflake" {
  username     = "admin"
  account      = "myaccount"
  region       = "us-west-2"
  private_key_path = "/path/to/rsa_key.p8"
  # or
  private_key = var.snowflake_private_key
}
```

### Environment Variables

You can also use environment variables:

```bash
export SNOWFLAKE_USER="admin"
export SNOWFLAKE_PASSWORD="password"
export SNOWFLAKE_ACCOUNT="myaccount"
export SNOWFLAKE_REGION="us-west-2"
```

## Core Snowflake Resources

### Warehouse

A warehouse is a cluster of compute resources in Snowflake.

```hcl
resource "snowflake_warehouse" "analytics" {
  name           = "ANALYTICS_WH"
  warehouse_size = "MEDIUM"
  auto_suspend   = 60
  auto_resume    = true
  initially_suspended = true
  
  comment = "Warehouse for analytics workloads"
}
```

**Key Attributes:**
- `warehouse_size`: X-SMALL, SMALL, MEDIUM, LARGE, X-LARGE, XX-LARGE, XXX-LARGE, X4-LARGE, X5-LARGE, X6-LARGE
- `auto_suspend`: Seconds before warehouse suspends (default: 60)
- `auto_resume`: Automatically resume when queries are submitted
- `initially_suspended`: Start in suspended state

### Database

```hcl
resource "snowflake_database" "analytics_db" {
  name    = "ANALYTICS_DB"
  comment = "Database for analytics data"
  
  data_retention_time_in_days = 30
}
```

**Key Attributes:**
- `name`: Database name (must be uppercase)
- `comment`: Description
- `data_retention_time_in_days`: Time Travel retention period

### Schema

```hcl
resource "snowflake_schema" "analytics_schema" {
  database = snowflake_database.analytics_db.name
  name     = "ANALYTICS_SCHEMA"
  comment  = "Schema for analytics tables"
  
  data_retention_time_in_days = 7
  is_transient               = false
  is_managed                 = false
}
```

**Key Attributes:**
- `database`: Parent database
- `is_transient`: Transient schemas don't have Time Travel
- `is_managed`: Managed access schema (access controlled by schema owner)

### Table

```hcl
resource "snowflake_table" "users" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "USERS"
  comment  = "User information table"
  
  column {
    name = "ID"
    type = "NUMBER"
  }
  
  column {
    name     = "EMAIL"
    type     = "VARCHAR(255)"
    nullable = false
  }
  
  column {
    name    = "CREATED_AT"
    type    = "TIMESTAMP_NTZ"
    default = "CURRENT_TIMESTAMP()"
  }
  
  primary_key {
    keys = ["ID"]
  }
}
```

**Column Types:**
- `NUMBER`, `FLOAT`, `DOUBLE`
- `VARCHAR`, `CHAR`, `STRING`, `TEXT`
- `BOOLEAN`
- `DATE`, `TIME`, `TIMESTAMP_NTZ`, `TIMESTAMP_LTZ`, `TIMESTAMP_TZ`
- `VARIANT`, `OBJECT`, `ARRAY`
- `BINARY`, `GEOGRAPHY`

### View

```hcl
resource "snowflake_view" "active_users" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "ACTIVE_USERS"
  comment  = "View of active users"
  
  statement = <<-SQL
    SELECT 
      ID,
      EMAIL,
      CREATED_AT
    FROM ${snowflake_table.users.name}
    WHERE CREATED_AT > DATEADD(day, -30, CURRENT_DATE())
  SQL
  
  is_secure = false
  or_replace = false
}
```

### User

```hcl
resource "snowflake_user" "analyst" {
  name         = "ANALYST_USER"
  comment      = "User for data analysts"
  login_name   = "analyst"
  password     = var.analyst_password
  email        = "analyst@example.com"
  disabled     = false
  default_warehouse = snowflake_warehouse.analytics.name
  default_role     = "ANALYST_ROLE"
  
  must_change_password = true
}
```

### Role

```hcl
resource "snowflake_role" "analyst_role" {
  name    = "ANALYST_ROLE"
  comment = "Role for data analysts"
}
```

### Grant Privileges

```hcl
# Grant usage on warehouse
resource "snowflake_warehouse_grant" "analyst_warehouse" {
  warehouse_name = snowflake_warehouse.analytics.name
  privilege     = "USAGE"
  roles         = [snowflake_role.analyst_role.name]
}

# Grant usage on database
resource "snowflake_database_grant" "analyst_database" {
  database_name = snowflake_database.analytics_db.name
  privilege     = "USAGE"
  roles         = [snowflake_role.analyst_role.name]
}

# Grant usage on schema
resource "snowflake_schema_grant" "analyst_schema" {
  database_name = snowflake_database.analytics_db.name
  schema_name   = snowflake_schema.analytics_schema.name
  privilege     = "USAGE"
  roles         = [snowflake_role.analyst_role.name]
}

# Grant select on table
resource "snowflake_table_grant" "analyst_table" {
  database_name = snowflake_database.analytics_db.name
  schema_name   = snowflake_schema.analytics_schema.name
  table_name    = snowflake_table.users.name
  privilege     = "SELECT"
  roles         = [snowflake_role.analyst_role.name]
}
```

### Grant Role to User

```hcl
resource "snowflake_role_grants" "analyst_role_grants" {
  role_name = snowflake_role.analyst_role.name
  users     = [snowflake_user.analyst.name]
}
```

## Advanced Snowflake Resources

### File Format

```hcl
resource "snowflake_file_format" "csv_format" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "CSV_FORMAT"
  
  format_type = "CSV"
  compression = "AUTO"
  
  csv_compression = "AUTO"
  csv_field_delimiter = ","
  csv_record_delimiter = "\n"
  csv_skip_header = 1
  csv_skip_blank_lines = true
  csv_error_on_column_count_mismatch = false
}
```

### Stage

```hcl
resource "snowflake_stage" "data_stage" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "DATA_STAGE"
  comment  = "Stage for loading data"
  
  url = "s3://my-bucket/data/"
  
  storage_integration = snowflake_storage_integration.s3_integration.name
  
  file_format = "CSV"
  copy_options = "ON_ERROR='SKIP_FILE'"
}
```

### Storage Integration

```hcl
resource "snowflake_storage_integration" "s3_integration" {
  name    = "S3_INTEGRATION"
  comment = "Integration with S3 bucket"
  type    = "EXTERNAL_STAGE"
  
  enabled = true
  
  storage_provider = "S3"
  storage_aws_external_id = var.aws_external_id
  storage_aws_iam_user_arn = var.aws_iam_user_arn
  
  storage_allowed_locations = ["s3://my-bucket/data/"]
}
```

### Pipe

```hcl
resource "snowflake_pipe" "data_pipe" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "DATA_PIPE"
  comment  = "Pipe for continuous data loading"
  
  copy_statement = <<-SQL
    COPY INTO ${snowflake_table.users.name}
    FROM @${snowflake_stage.data_stage.name}
    FILE_FORMAT = (FORMAT_NAME = ${snowflake_file_format.csv_format.name})
  SQL
  
  auto_ingest = true
}
```

### Task

```hcl
resource "snowflake_task" "daily_aggregation" {
  database      = snowflake_database.analytics_db.name
  schema        = snowflake_schema.analytics_schema.name
  name          = "DAILY_AGGREGATION"
  comment       = "Daily aggregation task"
  warehouse     = snowflake_warehouse.analytics.name
  sql_statement = <<-SQL
    INSERT INTO AGGREGATED_DATA
    SELECT 
      DATE_TRUNC('day', created_at) as date,
      COUNT(*) as count
    FROM USERS
    WHERE created_at >= CURRENT_DATE() - 1
    GROUP BY DATE_TRUNC('day', created_at)
  SQL
  
  schedule = "USING CRON 0 2 * * * UTC"
  enabled  = true
}
```

### Function

```hcl
resource "snowflake_function" "calculate_age" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "CALCULATE_AGE"
  comment  = "Calculate age from birth date"
  
  arguments {
    name = "birth_date"
    type = "DATE"
  }
  
  return_type = "NUMBER"
  statement   = <<-SQL
    DATEDIFF('year', birth_date, CURRENT_DATE())
  SQL
  
  language = "SQL"
}
```

### Procedure

```hcl
resource "snowflake_procedure" "cleanup_old_data" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "CLEANUP_OLD_DATA"
  comment  = "Procedure to cleanup old data"
  
  language = "SQL"
  return_type = "VARCHAR"
  
  statement = <<-SQL
    BEGIN
      DELETE FROM USERS
      WHERE created_at < DATEADD(day, -365, CURRENT_DATE());
      RETURN 'Cleanup completed';
    END
  SQL
}
```

## Data Sources

### Get Current Account

```hcl
data "snowflake_current_account" "current" {}

output "account_locator" {
  value = data.snowflake_current_account.current.account_locator
}
```

### Get Current Role

```hcl
data "snowflake_current_role" "current" {}

output "current_role" {
  value = data.snowflake_current_role.current.name
}
```

### Get System Generate SCIM Parameters

```hcl
data "snowflake_system_generate_scim_access_token" "scim" {
  integration_name = "AAD_PROVISIONING"
}

output "scim_access_token" {
  value     = data.snowflake_system_generate_scim_access_token.scim.access_token
  sensitive = true
}
```

## Best Practices

### 1. Use Variables for Sensitive Data

```hcl
variable "snowflake_password" {
  type      = string
  sensitive = true
}

variable "snowflake_private_key" {
  type      = string
  sensitive = true
}
```

### 2. Organize Resources by Environment

```hcl
# environments/dev/main.tf
module "snowflake" {
  source = "../../modules/snowflake"
  
  environment = "dev"
  warehouse_size = "SMALL"
}

# environments/prod/main.tf
module "snowflake" {
  source = "../../modules/snowflake"
  
  environment = "prod"
  warehouse_size = "LARGE"
}
```

### 3. Use Modules for Reusability

```hcl
# modules/snowflake-database/main.tf
resource "snowflake_database" "main" {
  name    = var.database_name
  comment = var.comment
}

resource "snowflake_schema" "main" {
  database = snowflake_database.main.name
  name     = var.schema_name
  comment  = var.schema_comment
}
```

### 4. Grant Least Privilege

```hcl
# Grant only necessary privileges
resource "snowflake_table_grant" "read_only" {
  database_name = snowflake_database.analytics_db.name
  schema_name   = snowflake_schema.analytics_schema.name
  table_name    = snowflake_table.users.name
  privilege     = "SELECT"  # Read-only, not ALL
  roles         = [snowflake_role.analyst_role.name]
}
```

### 5. Use Tags for Organization

```hcl
resource "snowflake_database" "analytics_db" {
  name    = "ANALYTICS_DB"
  comment = "Database for analytics"
  
  tag {
    name  = "ENVIRONMENT"
    value = "PRODUCTION"
  }
  
  tag {
    name  = "TEAM"
    value = "DATA_ENGINEERING"
  }
}
```

### 6. Manage Warehouse Sizing

```hcl
locals {
  warehouse_size = var.environment == "prod" ? "LARGE" : "SMALL"
}

resource "snowflake_warehouse" "analytics" {
  name           = "ANALYTICS_WH"
  warehouse_size = local.warehouse_size
  auto_suspend   = 60
}
```

### 7. Use Data Retention Policies

```hcl
resource "snowflake_database" "analytics_db" {
  name    = "ANALYTICS_DB"
  comment = "Database for analytics"
  
  # 30 days Time Travel
  data_retention_time_in_days = 30
}
```

### 8. Secure Sensitive Resources

```hcl
resource "snowflake_view" "sensitive_data" {
  database = snowflake_database.analytics_db.name
  schema   = snowflake_schema.analytics_schema.name
  name     = "SENSITIVE_DATA"
  
  statement = "SELECT * FROM USERS WHERE sensitive = true"
  is_secure = true  # Secure view
}
```

## Common Patterns

### Complete Database Setup

```hcl
# Database
resource "snowflake_database" "analytics" {
  name    = "ANALYTICS"
  comment = "Analytics database"
}

# Schema
resource "snowflake_schema" "raw" {
  database = snowflake_database.analytics.name
  name     = "RAW"
  comment  = "Raw data schema"
}

# Warehouse
resource "snowflake_warehouse" "analytics" {
  name           = "ANALYTICS_WH"
  warehouse_size = "MEDIUM"
  auto_suspend   = 60
}

# Role
resource "snowflake_role" "analyst" {
  name = "ANALYST_ROLE"
}

# Grants
resource "snowflake_database_grant" "analyst_db" {
  database_name = snowflake_database.analytics.name
  privilege     = "USAGE"
  roles         = [snowflake_role.analyst.name]
}

resource "snowflake_schema_grant" "analyst_schema" {
  database_name = snowflake_database.analytics.name
  schema_name   = snowflake_schema.raw.name
  privilege     = "USAGE"
  roles         = [snowflake_role.analyst.name]
}

resource "snowflake_warehouse_grant" "analyst_wh" {
  warehouse_name = snowflake_warehouse.analytics.name
  privilege      = "USAGE"
  roles          = [snowflake_role.analyst.name]
}
```

### Multi-Environment Setup

```hcl
locals {
  environments = {
    dev = {
      warehouse_size = "SMALL"
      retention_days = 7
    }
    prod = {
      warehouse_size = "LARGE"
      retention_days = 30
    }
  }
  
  env_config = local.environments[var.environment]
}

resource "snowflake_warehouse" "analytics" {
  name           = "ANALYTICS_WH_${upper(var.environment)}"
  warehouse_size = local.env_config.warehouse_size
  auto_suspend   = 60
}

resource "snowflake_database" "analytics" {
  name    = "ANALYTICS_${upper(var.environment)}"
  comment = "Analytics database for ${var.environment}"
  
  data_retention_time_in_days = local.env_config.retention_days
}
```

## Troubleshooting

### Common Issues

1. **Authentication Failures**
   - Verify credentials
   - Check account and region
   - Ensure user has necessary permissions

2. **Naming Issues**
   - Snowflake identifiers are case-insensitive but stored uppercase
   - Use uppercase in Terraform configuration
   - Special characters may need quotes

3. **Privilege Errors**
   - Ensure the Terraform user has ACCOUNTADMIN or appropriate privileges
   - Check role grants
   - Verify object ownership

4. **State Drift**
   - Use `terraform refresh` to sync state
   - Review `terraform plan` output carefully

## Summary

- **Provider Setup**: Configure authentication (password, OAuth, or key pair)
- **Core Resources**: Warehouses, databases, schemas, tables, views
- **Security**: Users, roles, and grants
- **Advanced**: Stages, pipes, tasks, functions, procedures
- **Best Practices**: Variables, modules, least privilege, tags
- **Multi-Environment**: Use variables and modules for different environments

Terraform with Snowflake enables Infrastructure as Code for your data platform, ensuring consistency, reproducibility, and proper governance.

