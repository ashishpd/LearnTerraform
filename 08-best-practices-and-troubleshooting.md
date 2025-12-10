# Best Practices and Troubleshooting

## Best Practices

### 1. Code Organization

#### File Structure

```
project/
├── main.tf              # Primary resources
├── variables.tf         # Variable declarations
├── outputs.tf           # Output definitions
├── providers.tf         # Provider configuration
├── terraform.tf         # Terraform settings, backend
├── terraform.tfvars     # Variable values (gitignored)
├── .terraform/          # Provider plugins (gitignored)
├── terraform.tfstate    # State file (gitignored)
└── modules/             # Reusable modules
    ├── vpc/
    ├── compute/
    └── security/
```

#### File Naming Conventions

- Use descriptive names: `database.tf`, `networking.tf`
- Group related resources together
- Keep files focused and manageable

### 2. Version Constraints

Always pin provider and Terraform versions:

```hcl
terraform {
  required_version = ">= 1.0, < 2.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # >= 5.0, < 6.0
    }
  }
}
```

**Version Operators:**
- `=`: Exact version
- `!=`: Not equal
- `>`, `>=`, `<`, `<=`: Comparison
- `~>`: Pessimistic constraint (allows patch updates)

### 3. Use Variables

Avoid hardcoding values:

```hcl
# Bad
resource "aws_instance" "web" {
  instance_type = "t2.micro"
  ami           = "ami-0c55b159cbfafe1f0"
}

# Good
variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "ami_id" {
  type = string
}

resource "aws_instance" "web" {
  instance_type = var.instance_type
  ami           = var.ami_id
}
```

### 4. Add Descriptions

Document all variables, outputs, and resources:

```hcl
variable "instance_type" {
  description = "EC2 instance type for web servers"
  type        = string
}

output "instance_id" {
  description = "ID of the created EC2 instance"
  value       = aws_instance.web.id
}
```

### 5. Use Tags

Tag all resources consistently:

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
    CreatedAt   = timestamp()
  }
}

resource "aws_instance" "web" {
  # ...
  tags = merge(local.common_tags, {
    Name = "web-server"
    Role = "web"
  })
}
```

### 6. Validate Inputs

Add validation to variables:

```hcl
variable "instance_count" {
  type        = number
  description = "Number of instances"
  
  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}

variable "environment" {
  type = string
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

### 7. Use Modules

Break down complex configurations into modules:

```hcl
# Instead of one large file, use modules
module "networking" {
  source = "./modules/networking"
  # ...
}

module "compute" {
  source = "./modules/compute"
  # ...
}
```

### 8. Remote State

Always use remote state for:
- Team collaboration
- Production environments
- Shared infrastructure

```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

### 9. State Locking

Always enable state locking:

```hcl
terraform {
  backend "s3" {
    dynamodb_table = "terraform-locks"  # Required
  }
}
```

### 10. Use Workspaces or Separate Directories

For multiple environments:

```hcl
# Option 1: Workspaces (similar environments)
terraform workspace select prod

# Option 2: Separate directories (recommended for prod)
environments/
  dev/
  staging/
  prod/
```

### 11. Format and Validate

Always format and validate code:

```bash
# Format code
terraform fmt -recursive

# Validate syntax
terraform validate

# Check before applying
terraform plan
```

### 12. Use .gitignore

Never commit sensitive files:

```gitignore
# .gitignore
*.tfstate
*.tfstate.*
.terraform/
.terraform.lock.hcl
*.tfvars
*.tfvars.json
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.terraformrc
terraform.rc
```

### 13. Use Locals for Repeated Values

```hcl
locals {
  project_name = "my-project"
  environment  = "prod"
  common_tags = {
    Project     = local.project_name
    Environment = local.environment
  }
}

resource "aws_instance" "web" {
  tags = local.common_tags
}
```

### 14. Use Data Sources

Query existing resources instead of hardcoding:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*-amd64-server-*"]
  }
}

resource "aws_instance" "web" {
  ami = data.aws_ami.ubuntu.id
}
```

### 15. Use Lifecycle Rules

Control resource lifecycle:

```hcl
resource "aws_instance" "web" {
  # ...
  
  lifecycle {
    create_before_destroy = true
    prevent_destroy       = false
    ignore_changes        = [tags, user_data]
  }
}
```

### 16. Use Conditional Expressions

Make resources conditional:

```hcl
resource "aws_instance" "web" {
  count = var.create_instance ? 1 : 0
  # ...
}

resource "aws_db_instance" "main" {
  count = var.environment == "prod" ? 1 : 0
  # ...
}
```

### 17. Use for_each Instead of count When Possible

```hcl
# Prefer for_each for better control
resource "aws_instance" "web" {
  for_each = {
    web1 = "us-east-1a"
    web2 = "us-east-1b"
  }
  
  availability_zone = each.value
  # ...
}
```

### 18. Use Outputs

Expose important values:

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web.id
}

output "instance_ip" {
  description = "Public IP address"
  value       = aws_instance.web.public_ip
}
```

### 19. Test Incrementally

- Start small
- Test frequently
- Use `terraform plan` before `apply`
- Test in dev before prod

### 20. Document Complex Logic

```hcl
# Calculate subnet CIDR based on availability zone index
# Formula: base_cidr + (az_index * 256)
locals {
  subnet_cidrs = [
    for i, az in var.availability_zones :
    cidrsubnet(var.vpc_cidr, 8, i)
  ]
}
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Provider Not Found

**Error:**
```
Error: Failed to query available provider packages
```

**Solution:**
```bash
# Initialize providers
terraform init

# Update providers
terraform init -upgrade
```

#### 2. State Locked

**Error:**
```
Error: Error acquiring the state lock
```

**Solution:**
```bash
# Wait for lock to release
# Or if stuck:
terraform force-unlock <LOCK_ID>
```

#### 3. Resource Already Exists

**Error:**
```
Error: resource already exists
```

**Solution:**
```bash
# Import existing resource
terraform import <resource_type>.<name> <resource_id>
```

#### 4. Invalid Configuration

**Error:**
```
Error: Invalid value for input variable
```

**Solution:**
```bash
# Validate configuration
terraform validate

# Check variable values
terraform plan
```

#### 5. State Out of Sync

**Error:**
```
Error: Resource not found
```

**Solution:**
```bash
# Refresh state
terraform refresh

# Or remove from state if deleted outside Terraform
terraform state rm <resource>
```

#### 6. Dependency Cycle

**Error:**
```
Error: Cycle detected
```

**Solution:**
- Review resource dependencies
- Use `depends_on` for explicit dependencies
- Break circular dependencies

#### 7. Provider Authentication

**Error:**
```
Error: authentication failed
```

**Solution:**
- Check credentials
- Verify IAM permissions
- Use correct AWS profile/region

#### 8. Module Not Found

**Error:**
```
Error: Failed to download module
```

**Solution:**
```bash
# Re-initialize
terraform init

# Check module source path
# Verify network connectivity
```

#### 9. Invalid Syntax

**Error:**
```
Error: Invalid expression
```

**Solution:**
```bash
# Format code
terraform fmt

# Validate
terraform validate
```

#### 10. Workspace Issues

**Error:**
```
Error: Workspace not found
```

**Solution:**
```bash
# List workspaces
terraform workspace list

# Create workspace
terraform workspace new <name>

# Select workspace
terraform workspace select <name>
```

### Debugging Techniques

#### 1. Enable Debug Logging

```bash
# Set debug level
export TF_LOG=DEBUG
terraform plan

# Or for specific operations
TF_LOG=DEBUG terraform apply
```

#### 2. Use terraform console

Interactive console for testing expressions:

```bash
terraform console

> var.instance_type
"t2.micro"
> aws_instance.web.id
"i-1234567890abcdef0"
```

#### 3. Review Plan Output

```bash
# Detailed plan
terraform plan -detailed-exitcode

# Save plan
terraform plan -out=tfplan
terraform show tfplan
```

#### 4. Check State

```bash
# List resources
terraform state list

# Show resource
terraform state show <resource>

# Pull state
terraform state pull > state.json
```

#### 5. Validate Before Apply

```bash
# Always plan first
terraform plan

# Review changes carefully
# Then apply
terraform apply
```

### Common Mistakes

1. **Committing state files** - Never commit `.tfstate` files
2. **Hardcoding values** - Always use variables
3. **No version constraints** - Pin provider versions
4. **Missing descriptions** - Document everything
5. **No validation** - Validate inputs
6. **Local state in teams** - Use remote state
7. **No locking** - Enable state locking
8. **Applying without plan** - Always plan first
9. **Wrong workspace** - Verify workspace before apply
10. **No backups** - Backup state regularly

## Summary

### Best Practices Checklist

- [ ] Organized file structure
- [ ] Version constraints on providers
- [ ] Variables instead of hardcoding
- [ ] Descriptions on all variables/outputs
- [ ] Consistent tagging
- [ ] Input validation
- [ ] Modular structure
- [ ] Remote state backend
- [ ] State locking enabled
- [ ] Environment separation
- [ ] Code formatted and validated
- [ ] .gitignore configured
- [ ] Locals for repeated values
- [ ] Data sources for queries
- [ ] Lifecycle rules where needed
- [ ] Conditional resources
- [ ] Outputs for important values
- [ ] Incremental testing
- [ ] Documentation

### Troubleshooting Checklist

- [ ] Check error messages carefully
- [ ] Run `terraform validate`
- [ ] Run `terraform fmt`
- [ ] Check state with `terraform state list`
- [ ] Review plan output
- [ ] Enable debug logging if needed
- [ ] Check provider authentication
- [ ] Verify workspace/environment
- [ ] Check for state locks
- [ ] Review dependencies

Following best practices and understanding common issues will help you use Terraform effectively and avoid problems.

