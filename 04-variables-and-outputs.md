# Variables and Outputs

## Variables

### What are Variables?

**Variables** allow you to parameterize your Terraform configurations, making them reusable and flexible. Instead of hardcoding values, you define variables that can be set at runtime.

### Variable Declaration

```hcl
variable "instance_type" {
  description = "The EC2 instance type"
  type        = string
  default     = "t2.micro"
}
```

### Variable Arguments

#### description

Document what the variable is for:

```hcl
variable "region" {
  description = "AWS region for resources"
  type        = string
}
```

#### type

Specify the variable type:

```hcl
# String
variable "name" {
  type = string
}

# Number
variable "count" {
  type = number
}

# Boolean
variable "enabled" {
  type = bool
}

# List
variable "zones" {
  type = list(string)
}

# Map
variable "tags" {
  type = map(string)
}

# Object
variable "config" {
  type = object({
    name = string
    age  = number
  })
}

# Tuple
variable "mixed" {
  type = tuple([string, number, bool])
}

# Set
variable "unique_values" {
  type = set(string)
}

# Any
variable "flexible" {
  type = any
}
```

#### default

Provide a default value:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

#### sensitive

Mark sensitive variables (won't show in logs):

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

#### validation

Add validation rules:

```hcl
variable "instance_type" {
  type = string
  
  validation {
    condition     = can(regex("^t[23]\\.[a-z]+$", var.instance_type))
    error_message = "Instance type must be a valid t2 or t3 instance type."
  }
}

variable "port" {
  type = number
  
  validation {
    condition     = var.port > 0 && var.port <= 65535
    error_message = "Port must be between 1 and 65535."
  }
}
```

### Using Variables

Reference variables with `var.variable_name`:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
  
  tags = {
    Name = var.instance_name
  }
}
```

### Variable Assignment Methods

#### 1. Command Line (`-var`)

```bash
terraform apply -var="instance_type=t3.large" -var="region=us-west-2"
```

#### 2. Variable Files (`.tfvars`)

```hcl
# terraform.tfvars
instance_type = "t3.large"
region        = "us-west-2"
tags = {
  Environment = "Production"
}
```

```bash
terraform apply -var-file="terraform.tfvars"
```

#### 3. Auto-loaded Files

Terraform automatically loads:
- `terraform.tfvars`
- `terraform.tfvars.json`
- `*.auto.tfvars`
- `*.auto.tfvars.json`

#### 4. Environment Variables

Prefix with `TF_VAR_`:

```bash
export TF_VAR_instance_type=t3.large
export TF_VAR_region=us-west-2
terraform apply
```

#### 5. Default Values

If no value is provided, the default is used:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"  # Used if not specified
}
```

### Variable Precedence

1. Environment variables (`TF_VAR_*`)
2. `terraform.tfvars` files
3. `-var` and `-var-file` flags
4. Default values

### Complex Variable Examples

#### List Variable

```hcl
variable "availability_zones" {
  type        = list(string)
  description = "List of availability zones"
  default     = ["us-east-1a", "us-east-1b"]
}

# Usage
resource "aws_subnet" "public" {
  count             = length(var.availability_zones)
  availability_zone = var.availability_zones[count.index]
  # ...
}
```

#### Map Variable

```hcl
variable "instance_config" {
  type = map(object({
    instance_type = string
    ami           = string
  }))
  default = {
    web = {
      instance_type = "t3.medium"
      ami           = "ami-0c55b159cbfafe1f0"
    }
    app = {
      instance_type = "t3.small"
      ami           = "ami-0c55b159cbfafe1f0"
    }
  }
}

# Usage
resource "aws_instance" "servers" {
  for_each      = var.instance_config
  ami           = each.value.ami
  instance_type = each.value.instance_type
  # ...
}
```

#### Object Variable

```hcl
variable "database_config" {
  type = object({
    engine         = string
    engine_version = string
    instance_class = string
    allocated_storage = number
  })
  default = {
    engine         = "mysql"
    engine_version = "8.0"
    instance_class = "db.t3.micro"
    allocated_storage = 20
  }
}

# Usage
resource "aws_db_instance" "main" {
  engine         = var.database_config.engine
  engine_version = var.database_config.engine_version
  instance_class = var.database_config.instance_class
  allocated_storage = var.database_config.allocated_storage
}
```

## Outputs

### What are Outputs?

**Outputs** expose values from your Terraform configuration. They can be:
- Displayed after `terraform apply`
- Used by other configurations
- Queried with `terraform output`

### Output Declaration

```hcl
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
}
```

### Output Arguments

#### description

Document the output:

```hcl
output "instance_ip" {
  description = "Public IP address of the instance"
  value       = aws_instance.web.public_ip
}
```

#### value

The value to output (required):

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

#### sensitive

Hide sensitive values:

```hcl
output "db_password" {
  value     = aws_db_instance.main.password
  sensitive = true
}
```

#### depends_on

Explicit dependencies:

```hcl
output "instance_id" {
  value       = aws_instance.web.id
  depends_on  = [aws_security_group.web]
}
```

### Using Outputs

#### Display Outputs

```bash
# Show all outputs
terraform output

# Show specific output
terraform output instance_id

# Show as JSON
terraform output -json
```

#### Reference Outputs

In the same configuration:

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

# Can reference other outputs
output "instance_url" {
  value = "https://${aws_instance.web.public_ip}"
}
```

From modules:

```hcl
module "vpc" {
  source = "./modules/vpc"
  # ...
}

# Reference module output
output "vpc_id" {
  value = module.vpc.vpc_id
}
```

### Common Output Examples

#### Simple Values

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

#### Complex Values

```hcl
output "instance_details" {
  value = {
    id         = aws_instance.web.id
    public_ip  = aws_instance.web.public_ip
    private_ip = aws_instance.web.private_ip
  }
}
```

#### Lists

```hcl
output "instance_ids" {
  value = aws_instance.web[*].id
}

# Or with for_each
output "instance_ids" {
  value = [for instance in aws_instance.web : instance.id]
}
```

#### Conditional Outputs

```hcl
output "instance_endpoint" {
  value = var.environment == "prod" ? aws_instance.web.public_ip : aws_instance.web.private_ip
}
```

#### Formatted Strings

```hcl
output "connection_string" {
  value = "ssh -i key.pem ec2-user@${aws_instance.web.public_ip}"
}
```

### Output Best Practices

1. **Document outputs**: Always include descriptions
2. **Mark sensitive data**: Use `sensitive = true` for passwords, keys, etc.
3. **Output useful values**: IDs, IPs, endpoints, connection strings
4. **Keep outputs minimal**: Only output what's needed
5. **Use consistent naming**: Follow naming conventions

## Variable and Output Patterns

### Environment-Specific Configurations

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

# terraform.tfvars
environment = "prod"
instance_config = {
  dev = {
    instance_type = "t2.micro"
    min_size      = 1
    max_size      = 2
  }
  prod = {
    instance_type = "t3.large"
    min_size      = 3
    max_size      = 10
  }
}
```

### Conditional Resource Creation

```hcl
variable "create_database" {
  type    = bool
  default = false
}

resource "aws_db_instance" "main" {
  count = var.create_database ? 1 : 0
  # ...
}

output "database_endpoint" {
  value = var.create_database ? aws_db_instance.main[0].endpoint : null
}
```

### Multi-Region Configuration

```hcl
variable "regions" {
  type = map(object({
    cidr_block = string
  }))
  default = {
    us-east-1 = {
      cidr_block = "10.0.0.0/16"
    }
    us-west-2 = {
      cidr_block = "10.1.0.0/16"
    }
  }
}
```

## Summary

- **Variables**: Parameterize configurations for reusability
- **Types**: string, number, bool, list, map, object, tuple, set, any
- **Assignment**: Command line, files, environment variables, defaults
- **Validation**: Ensure variables meet requirements
- **Outputs**: Expose values from configurations
- **Sensitive**: Mark sensitive variables and outputs
- **Best Practices**: Document, validate, and organize variables and outputs

Variables and outputs are essential for creating flexible, reusable Terraform configurations.

