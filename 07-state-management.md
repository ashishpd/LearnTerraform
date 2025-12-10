# State Management

## Understanding Terraform State

### What is State?

Terraform **state** is a file (or database) that maps your configuration to real-world resources. It's a critical component that enables Terraform to:

1. **Track Resources**: Know which resources it manages
2. **Determine Dependencies**: Understand relationships between resources
3. **Plan Changes**: Compare desired state with current state
4. **Performance**: Query state instead of APIs for faster operations

### State File Structure

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "serial": 1,
  "lineage": "abc123-def456-...",
  "outputs": {},
  "resources": [
    {
      "mode": "managed",
      "type": "aws_instance",
      "name": "web",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "schema_version": 1,
          "attributes": {
            "ami": "ami-0c55b159cbfafe1f0",
            "id": "i-1234567890abcdef0",
            "instance_type": "t2.micro",
            "tags": {
              "Name": "WebServer"
            }
          },
          "sensitive_attributes": [],
          "private": "..."
        }
      ]
    }
  ]
}
```

### State File Location

By default, state is stored locally:

```
terraform.tfstate          # Current state
terraform.tfstate.backup   # Previous state backup
```

## Local State

### Default Behavior

When no backend is configured, Terraform stores state locally in `terraform.tfstate`.

**Pros:**
- Simple to start
- No setup required
- Fast access

**Cons:**
- Not suitable for teams
- No state locking
- Risk of loss
- No versioning

### When to Use Local State

- Learning and experimentation
- Personal projects
- Single-user scenarios
- Temporary infrastructure

## Remote State

### Why Remote State?

1. **Team Collaboration**: Multiple team members can work together
2. **State Locking**: Prevents concurrent modifications
3. **Backup and Recovery**: State is stored safely
4. **Centralized Management**: Single source of truth

### Backend Configuration

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "path/to/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### Common Backends

#### S3 Backend (AWS)

```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state-bucket"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
    
    # Optional: Enable versioning
    # versioning = true
  }
}
```

**Setup:**
1. Create S3 bucket for state
2. Create DynamoDB table for locking
3. Configure backend in Terraform

#### Azure Storage Backend

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "terraform-state"
    storage_account_name = "tfstate12345"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```

#### GCS Backend (Google Cloud)

```hcl
terraform {
  backend "gcs" {
    bucket = "terraform-state-bucket"
    prefix = "prod/terraform.tfstate"
  }
}
```

#### Terraform Cloud Backend

```hcl
terraform {
  cloud {
    organization = "my-org"
    workspaces {
      name = "production"
    }
  }
}
```

#### Consul Backend

```hcl
terraform {
  backend "consul" {
    address = "consul.example.com:8500"
    path    = "terraform/state"
  }
}
```

### Backend Migration

Migrate from local to remote state:

```bash
# 1. Add backend configuration
# terraform {
#   backend "s3" { ... }
# }

# 2. Initialize (will prompt to migrate)
terraform init

# Terraform will ask:
# Do you want to copy existing state to the new backend?
# Enter "yes"
```

Migrate between backends:

```bash
# Change backend configuration, then:
terraform init -migrate-state
```

## State Locking

### What is State Locking?

State locking prevents multiple Terraform operations from running simultaneously, which could corrupt state.

### How Locking Works

1. Terraform acquires a lock before operations
2. Other operations wait for lock release
3. Lock is released after operation completes
4. If operation crashes, lock expires after timeout

### Backend Locking Support

- **S3 + DynamoDB**: Full locking support
- **Azure Storage**: Full locking support
- **GCS**: Full locking support
- **Terraform Cloud**: Full locking support
- **Local**: No locking (single user only)

### DynamoDB Lock Table

```hcl
# Create DynamoDB table for locking
resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-state-lock"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"
  
  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### Force Unlock

If a lock is stuck:

```bash
terraform force-unlock <LOCK_ID>
```

**Warning**: Only use when certain no other operation is running.

## State Commands

### terraform state list

List all resources in state:

```bash
terraform state list
# Output:
# aws_instance.web
# aws_security_group.web
# aws_vpc.main
```

### terraform state show

Show details of a specific resource:

```bash
terraform state show aws_instance.web
```

### terraform state pull

Download state file:

```bash
terraform state pull > state.json
```

### terraform state push

Upload state file:

```bash
terraform state push state.json
```

**Warning**: Use with extreme caution. Can corrupt state.

### terraform state mv

Move resources in state (rename):

```bash
# Rename resource in state
terraform state mv aws_instance.old aws_instance.new

# Move to different module
terraform state mv aws_instance.web module.compute.aws_instance.web
```

### terraform state rm

Remove resource from state (doesn't destroy it):

```bash
terraform state rm aws_instance.web
```

**Use case**: Resource was manually deleted or moved outside Terraform.

### terraform refresh

Update state with real-world resource values:

```bash
terraform refresh
```

**Note**: `terraform plan` and `terraform apply` automatically refresh.

## State Import

### Importing Existing Resources

Import resources that exist but aren't in state:

```bash
# Import syntax
terraform import <resource_type>.<resource_name> <resource_id>

# Example: Import EC2 instance
terraform import aws_instance.web i-1234567890abcdef0

# Example: Import with multiple IDs
terraform import aws_instance.web[0] i-1234567890abcdef0
```

### Import Process

1. **Add resource to configuration**:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```

2. **Import the resource**:

```bash
terraform import aws_instance.web i-1234567890abcdef0
```

3. **Verify and adjust**:

```bash
terraform plan
# Adjust configuration to match imported resource
```

### Import Blocks (Terraform 1.5+)

```hcl
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}

resource "aws_instance" "web" {
  # Configuration
}
```

Run `terraform plan` to generate import commands, then `terraform apply`.

## State Security

### Sensitive Data in State

State files may contain sensitive information:
- Passwords
- API keys
- Private keys
- Connection strings

### Protecting Sensitive Data

1. **Use `sensitive = true`**:

```hcl
output "db_password" {
  value     = aws_db_instance.main.password
  sensitive = true
}
```

2. **Encrypt state files**:

```hcl
terraform {
  backend "s3" {
    encrypt = true  # Encrypts state at rest
  }
}
```

3. **Restrict access**:

- Use IAM policies for S3 buckets
- Enable versioning
- Enable MFA delete
- Use bucket policies

4. **Never commit state files**:

```gitignore
# .gitignore
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
```

## State Best Practices

### 1. Use Remote Backends

Always use remote backends for:
- Team collaboration
- Production environments
- Shared infrastructure

### 2. Enable State Locking

Always enable locking to prevent corruption:

```hcl
terraform {
  backend "s3" {
    dynamodb_table = "terraform-locks"  # Required for locking
  }
}
```

### 3. Enable Encryption

Encrypt state at rest:

```hcl
terraform {
  backend "s3" {
    encrypt = true
  }
}
```

### 4. Enable Versioning

Enable versioning on state storage:

- S3: Enable bucket versioning
- Azure: Enable blob versioning
- GCS: Enable object versioning

### 5. Backup State

- Enable versioning on backend storage
- Regularly backup state files
- Test state recovery procedures

### 6. Use Workspaces Carefully

Workspaces share the same backend but have separate state:

```hcl
terraform {
  backend "s3" {
    key = "app/${terraform.workspace}/terraform.tfstate"
  }
}
```

### 7. Minimize State Size

- Don't store large files in state
- Use remote state backends for large configurations
- Consider state splitting for very large infrastructures

### 8. Regular State Maintenance

```bash
# Review state regularly
terraform state list

# Remove unused resources
terraform state rm <resource>

# Verify state matches reality
terraform plan
```

## State Troubleshooting

### State Locked

**Problem**: State is locked by another operation.

**Solution**:
1. Wait for operation to complete
2. If stuck, use `terraform force-unlock <LOCK_ID>`
3. Verify no other operations are running

### State Out of Sync

**Problem**: State doesn't match real infrastructure.

**Solution**:
```bash
# Refresh state
terraform refresh

# Or plan/apply (auto-refreshes)
terraform plan
```

### State Corruption

**Problem**: State file is corrupted.

**Solution**:
1. Restore from backup
2. Use `terraform state pull` to inspect
3. Manually fix JSON (risky)
4. Re-import resources if needed

### Missing Resources in State

**Problem**: Resources exist but aren't in state.

**Solution**:
```bash
# Import missing resources
terraform import <resource_type>.<name> <resource_id>
```

## Summary

- **State**: Maps configuration to real resources
- **Local State**: Simple but not for teams
- **Remote State**: Essential for collaboration
- **State Locking**: Prevents concurrent modifications
- **State Commands**: Manage and inspect state
- **Import**: Bring existing resources under management
- **Security**: Encrypt and protect sensitive data
- **Best Practices**: Remote backends, locking, encryption, backups

Proper state management is critical for reliable Terraform operations.

