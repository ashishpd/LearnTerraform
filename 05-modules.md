# Modules

## What are Modules?

A **module** is a container for multiple related resources that are used together. Modules allow you to:
- Organize and reuse configuration
- Encapsulate infrastructure components
- Share configurations across projects
- Create abstractions for complex infrastructure

## Module Structure

### Local Modules

A module is simply a directory containing Terraform configuration files:

```
modules/
  vpc/
    main.tf
    variables.tf
    outputs.tf
    README.md
```

### Root Module

The directory where you run `terraform` commands is the **root module**. All `.tf` files in the current directory are part of the root module.

## Creating a Module

### Basic Module Example

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = {
    Name = var.vpc_name
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  
  tags = {
    Name = "${var.vpc_name}-igw"
  }
}

# modules/vpc/variables.tf
variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
}

variable "vpc_name" {
  description = "Name tag for VPC"
  type        = string
}

# modules/vpc/outputs.tf
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "CIDR block of the VPC"
  value       = aws_vpc.main.cidr_block
}
```

## Using Modules

### Module Block Syntax

```hcl
module "module_name" {
  source = "./modules/vpc"
  
  # Pass variables
  vpc_cidr = "10.0.0.0/16"
  vpc_name = "my-vpc"
}

# Use module outputs
resource "aws_subnet" "public" {
  vpc_id     = module.vpc.vpc_id
  cidr_block = "10.0.1.0/24"
}
```

### Module Sources

#### Local Paths

```hcl
module "vpc" {
  source = "./modules/vpc"
}

module "vpc" {
  source = "../modules/vpc"
}
```

#### GitHub

```hcl
module "vpc" {
  source = "github.com/terraform-aws-modules/terraform-aws-vpc?ref=v5.0.0"
}
```

#### Git URLs

```hcl
module "vpc" {
  source = "git::https://example.com/vpc-module.git?ref=main"
}

module "vpc" {
  source = "git::ssh://git@example.com/vpc-module.git?ref=tags/v1.0.0"
}
```

#### Terraform Registry

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  
  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

#### S3 Buckets

```hcl
module "vpc" {
  source = "s3::https://s3.amazonaws.com/bucket/modules/vpc.zip"
}
```

#### HTTP URLs

```hcl
module "vpc" {
  source = "https://example.com/vpc-module.zip"
}
```

### Module Initialization

When you add or change a module source, run:

```bash
terraform init
```

This downloads the module and updates the `.terraform` directory.

## Module Composition

### Calling Modules from Modules

```hcl
# modules/network/main.tf
module "vpc" {
  source = "../vpc"
  
  vpc_cidr = var.vpc_cidr
  vpc_name = var.network_name
}

module "subnets" {
  source = "../subnets"
  
  vpc_id = module.vpc.vpc_id
  # ...
}
```

### Root Module Composition

```hcl
# root/main.tf
module "network" {
  source = "./modules/network"
  
  vpc_cidr     = "10.0.0.0/16"
  network_name = "production"
}

module "compute" {
  source = "./modules/compute"
  
  vpc_id    = module.network.vpc_id
  subnet_id = module.network.public_subnet_id
}
```

## Module Variables

### Variable Types in Modules

Modules accept the same variable types as root modules:

```hcl
# modules/ec2/variables.tf
variable "instance_count" {
  type    = number
  default = 1
}

variable "instance_config" {
  type = object({
    ami           = string
    instance_type = string
    tags          = map(string)
  })
}

variable "subnet_ids" {
  type = list(string)
}
```

### Passing Variables to Modules

```hcl
module "web_servers" {
  source = "./modules/ec2"
  
  instance_count = 3
  instance_config = {
    ami           = "ami-0c55b159cbfafe1f0"
    instance_type = "t3.medium"
    tags = {
      Role = "WebServer"
    }
  }
  subnet_ids = ["subnet-123", "subnet-456"]
}
```

## Module Outputs

### Defining Module Outputs

```hcl
# modules/vpc/outputs.tf
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "VPC CIDR block"
  value       = aws_vpc.main.cidr_block
}

output "igw_id" {
  description = "Internet Gateway ID"
  value       = aws_internet_gateway.main.id
}
```

### Using Module Outputs

```hcl
module "vpc" {
  source = "./modules/vpc"
  # ...
}

# Reference module outputs
resource "aws_subnet" "public" {
  vpc_id = module.vpc.vpc_id
  # ...
}

# Pass to other modules
module "compute" {
  source = "./modules/compute"
  
  vpc_id = module.vpc.vpc_id
}
```

## Module Best Practices

### 1. Single Responsibility

Each module should have a clear, single purpose:

```
modules/
  vpc/          # VPC and networking
  security/     # Security groups and IAM
  compute/      # EC2 instances
  database/     # RDS instances
```

### 2. Use Variables and Outputs

Make modules flexible with variables and expose outputs:

```hcl
# Good: Flexible module
variable "instance_type" {
  type    = string
  default = "t2.micro"
}

output "instance_id" {
  value = aws_instance.main.id
}
```

### 3. Document Modules

Include README files:

```markdown
# VPC Module

Creates a VPC with internet gateway.

## Usage

```hcl
module "vpc" {
  source = "./modules/vpc"
  
  vpc_cidr = "10.0.0.0/16"
  vpc_name = "my-vpc"
}
```

## Inputs

- `vpc_cidr` (required): CIDR block for VPC
- `vpc_name` (required): Name tag for VPC

## Outputs

- `vpc_id`: ID of the created VPC
- `vpc_cidr`: CIDR block of the VPC
```

### 4. Version Modules

Use Git tags for versioning:

```hcl
module "vpc" {
  source = "git::https://github.com/org/modules.git//vpc?ref=v1.2.0"
}
```

### 5. Keep Modules Small

Avoid creating monolithic modules. Break down into smaller, focused modules.

### 6. Use Consistent Naming

Follow naming conventions across modules:

```hcl
# Consistent variable naming
variable "environment" {}
variable "project_name" {}
variable "tags" {}
```

### 7. Validate Inputs

Add validation to module variables:

```hcl
variable "instance_count" {
  type        = number
  description = "Number of instances"
  
  validation {
    condition     = var.instance_count > 0 && var.instance_count <= 10
    error_message = "Instance count must be between 1 and 10."
  }
}
```

## Module Patterns

### Conditional Resources

```hcl
# modules/network/variables.tf
variable "create_nat_gateway" {
  type    = bool
  default = true
}

# modules/network/main.tf
resource "aws_nat_gateway" "main" {
  count = var.create_nat_gateway ? 1 : 0
  # ...
}
```

### Dynamic Resource Creation

```hcl
# modules/ec2/variables.tf
variable "instances" {
  type = map(object({
    instance_type = string
    subnet_id     = string
  }))
}

# modules/ec2/main.tf
resource "aws_instance" "main" {
  for_each      = var.instances
  instance_type = each.value.instance_type
  subnet_id     = each.value.subnet_id
  # ...
}
```

### Module Composition

```hcl
# Root module composes multiple modules
module "networking" {
  source = "./modules/networking"
  # ...
}

module "security" {
  source = "./modules/security"
  vpc_id = module.networking.vpc_id
  # ...
}

module "compute" {
  source = "./modules/compute"
  vpc_id    = module.networking.vpc_id
  sg_id     = module.security.web_sg_id
  # ...
}
```

## Public Module Registry

### Publishing Modules

1. Create a GitHub repository
2. Follow naming: `terraform-<PROVIDER>-<NAME>`
3. Add module structure
4. Tag releases
5. Publish to Terraform Registry

### Using Public Modules

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
  
  name = "my-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]
}
```

## Module Limitations

1. **No circular dependencies**: Modules cannot reference each other circularly
2. **State isolation**: Each module's resources are in the same state file
3. **Version constraints**: Must specify versions for remote modules
4. **Source changes**: Changing module source requires re-initialization

## Summary

- **Modules**: Reusable containers for related resources
- **Sources**: Local paths, Git, Terraform Registry, HTTP, S3
- **Variables**: Pass values into modules
- **Outputs**: Expose values from modules
- **Composition**: Build complex infrastructure from simple modules
- **Best Practices**: Single responsibility, documentation, versioning
- **Public Registry**: Share and reuse community modules

Modules are essential for creating maintainable, reusable Terraform configurations.

