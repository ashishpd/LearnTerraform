# Workspaces and Environments

## Workspaces

### What are Workspaces?

**Workspaces** (formerly called "environments") allow you to manage multiple distinct sets of infrastructure resources with the same configuration. Each workspace has its own state file, enabling you to manage dev, staging, and production environments separately.

### Important Note

Terraform **workspaces** are different from **Terraform Cloud workspaces**. This document covers CLI workspaces.

### Default Workspace

When you run Terraform, you're always in a workspace. The default workspace is called `default`. If you never explicitly create or switch workspaces, you're always in the `default` workspace.

### Workspace Commands

```bash
# List all workspaces
terraform workspace list

# Show current workspace
terraform workspace show

# Create a new workspace
terraform workspace new dev

# Switch to a workspace
terraform workspace select dev

# Delete a workspace (must switch away first)
terraform workspace select default
terraform workspace delete dev
```

### Using Workspaces

#### Creating Multiple Environments

```bash
# Create dev workspace
terraform workspace new dev
terraform workspace select dev
terraform apply

# Create staging workspace
terraform workspace new staging
terraform workspace select staging
terraform apply

# Create production workspace
terraform workspace new prod
terraform workspace select prod
terraform apply
```

#### Workspace-Specific Configuration

Use `terraform.workspace` to get the current workspace name:

```hcl
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t2.micro"
  
  tags = {
    Name        = "web-${terraform.workspace}"
    Environment = terraform.workspace
  }
}
```

#### Workspace-Specific Variables

```hcl
# Use workspace in variable defaults
variable "instance_count" {
  type = number
  default = terraform.workspace == "prod" ? 5 : 1
}

variable "instance_type" {
  type = map(string)
  default = {
    dev  = "t2.micro"
    staging = "t2.small"
    prod = "t3.medium"
  }
}

resource "aws_instance" "web" {
  count         = var.instance_count
  instance_type = lookup(var.instance_type, terraform.workspace, "t2.micro")
}
```

### Workspace State Files

Each workspace maintains its own state:

```
terraform.tfstate.d/
  dev/
    terraform.tfstate
  staging/
    terraform.tfstate
  prod/
    terraform.tfstate
```

### Remote Backend with Workspaces

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "terraform.tfstate"  # Workspace name is appended automatically
    region = "us-east-1"
  }
}
```

With workspaces, the state key becomes:
- `terraform.tfstate` (default workspace)
- `env:/dev/terraform.tfstate` (dev workspace)
- `env:/staging/terraform.tfstate` (staging workspace)

### Workspace Limitations

1. **Same configuration**: All workspaces use the same `.tf` files
2. **No isolation**: Workspaces don't provide true isolation
3. **Easy mistakes**: Can accidentally apply to wrong workspace
4. **State management**: All workspaces share the same backend

## Environment Management Strategies

### Strategy 1: Workspaces (Simple)

**Pros:**
- Simple to set up
- Single configuration
- Easy to switch

**Cons:**
- Same configuration for all environments
- Risk of applying to wrong environment
- Limited flexibility

**Use when:**
- Environments are similar
- Small teams
- Simple infrastructure

```hcl
# Single configuration, workspace-specific values
resource "aws_instance" "web" {
  instance_type = terraform.workspace == "prod" ? "t3.large" : "t2.micro"
  count         = terraform.workspace == "prod" ? 5 : 1
}
```

### Strategy 2: Separate Directories (Recommended)

**Pros:**
- Complete isolation
- Different configurations per environment
- Clear separation
- Less risk of mistakes

**Cons:**
- Code duplication
- More directories to manage

**Use when:**
- Environments differ significantly
- Need different configurations
- Want maximum safety

```
project/
  environments/
    dev/
      main.tf
      variables.tf
      terraform.tfvars
    staging/
      main.tf
      variables.tf
      terraform.tfvars
    prod/
      main.tf
      variables.tf
      terraform.tfvars
  modules/
    vpc/
    compute/
```

```hcl
# environments/dev/main.tf
module "infrastructure" {
  source = "../../modules"
  
  environment = "dev"
  instance_type = "t2.micro"
  instance_count = 1
}

# environments/prod/main.tf
module "infrastructure" {
  source = "../../modules"
  
  environment = "prod"
  instance_type = "t3.large"
  instance_count = 5
}
```

### Strategy 3: Workspaces with .tfvars Files

**Pros:**
- Single configuration
- Environment-specific values
- Better than workspaces alone

**Cons:**
- Still risk of wrong workspace
- Must remember to use correct .tfvars

```hcl
# terraform.tfvars.dev
instance_type = "t2.micro"
instance_count = 1
environment = "dev"

# terraform.tfvars.prod
instance_type = "t3.large"
instance_count = 5
environment = "prod"
```

```bash
terraform workspace select dev
terraform apply -var-file="terraform.tfvars.dev"

terraform workspace select prod
terraform apply -var-file="terraform.tfvars.prod"
```

### Strategy 4: Terraform Cloud Workspaces

**Pros:**
- Managed service
- Built-in collaboration
- Remote execution
- Policy as code
- Cost estimation

**Cons:**
- Requires Terraform Cloud account
- May have costs
- Learning curve

## Best Practices

### 1. Use Separate Directories for Production

```bash
# Never apply directly to prod
cd environments/prod
terraform plan  # Review carefully
terraform apply # Only after approval
```

### 2. Use Remote State with Workspace Prefixes

```hcl
terraform {
  backend "s3" {
    bucket = "terraform-state"
    key    = "app-name/${terraform.workspace}/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### 3. Lock Down Production

```hcl
# Use backend with DynamoDB locking
terraform {
  backend "s3" {
    bucket         = "terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### 4. Use Environment-Specific Variables

```hcl
# variables.tf
variable "environment" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_config" {
  type = map(object({
    instance_type = string
    min_size      = number
    max_size      = number
  }))
}

# terraform.tfvars.dev
environment = "dev"
instance_config = {
  dev = {
    instance_type = "t2.micro"
    min_size      = 1
    max_size      = 2
  }
}
```

### 5. Tag Resources by Environment

```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
    Project     = var.project_name
  }
}

resource "aws_instance" "web" {
  # ...
  tags = merge(local.common_tags, {
    Name = "web-${var.environment}"
  })
}
```

### 6. Use CI/CD for Production

```yaml
# .github/workflows/terraform.yml
name: Terraform
on:
  push:
    branches: [main]
jobs:
  terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: hashicorp/setup-terraform@v1
      - run: terraform init
      - run: terraform plan
      - run: terraform apply -auto-approve
        env:
          TF_WORKSPACE: prod
```

## Environment Promotion

### Manual Promotion

```bash
# 1. Apply to dev
cd environments/dev
terraform apply

# 2. Test in dev
# ... testing ...

# 3. Apply to staging
cd ../staging
terraform apply

# 4. Test in staging
# ... testing ...

# 5. Apply to prod
cd ../prod
terraform plan  # Review
terraform apply # After approval
```

### Automated Promotion

Use CI/CD pipelines to promote changes through environments automatically with proper approvals.

## Workspace vs. Separate Directories Comparison

| Feature | Workspaces | Separate Directories |
|---------|-----------|---------------------|
| Isolation | Partial | Complete |
| Configuration Flexibility | Same config | Different configs |
| Risk of Mistakes | Higher | Lower |
| Code Duplication | None | Some |
| Complexity | Lower | Higher |
| Best For | Similar environments | Different environments |

## Summary

- **Workspaces**: Multiple state files, same configuration
- **Separate Directories**: Complete isolation, different configurations
- **Best Practice**: Use separate directories for production
- **Remote State**: Essential for team collaboration
- **Tagging**: Always tag resources by environment
- **CI/CD**: Automate deployments with proper approvals
- **Safety**: Never apply directly to production without review

Choose the strategy that best fits your team size, infrastructure complexity, and safety requirements.

