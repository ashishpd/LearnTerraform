# Core Concepts: Providers, Resources, and State

## Providers

### What is a Provider?

A **provider** is a plugin that Terraform uses to interact with APIs of cloud platforms, SaaS providers, and other services. Providers translate Terraform configuration into API calls to create, read, update, and delete resources.

### Provider Configuration

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
  
  # Optional: Use environment variables or AWS credentials file
  # access_key = var.aws_access_key
  # secret_key = var.aws_secret_key
}

provider "azurerm" {
  features {}
  subscription_id = var.azure_subscription_id
}
```

### Common Providers

- **AWS**: `hashicorp/aws` - Amazon Web Services
- **Azure**: `hashicorp/azurerm` - Microsoft Azure
- **GCP**: `hashicorp/google` - Google Cloud Platform
- **Docker**: `kreuzwerker/docker` - Docker containers
- **Kubernetes**: `hashicorp/kubernetes` - Kubernetes clusters
- **GitHub**: `integrations/github` - GitHub repositories
- **Local**: `hashicorp/local` - Local file operations
- **Null**: `hashicorp/null` - No-op resources for testing

### Provider Requirements Block

The `required_providers` block specifies:
- **source**: The provider's registry location
- **version**: Version constraints (e.g., `~> 5.0` means >= 5.0 and < 6.0)

### Provider Aliases

Use aliases to configure multiple instances of the same provider:

```hcl
provider "aws" {
  alias  = "us_east"
  region = "us-east-1"
}

provider "aws" {
  alias  = "us_west"
  region = "us-west-2"
}

resource "aws_instance" "east" {
  provider = aws.us_east
  # ...
}

resource "aws_instance" "west" {
  provider = aws.us_west
  # ...
}
```

## Resources

### What is a Resource?

A **resource** is the most important element in Terraform. It represents a single infrastructure object that Terraform manages, such as:
- A virtual machine
- A database
- A network interface
- A storage bucket
- A load balancer

### Resource Syntax

```hcl
resource "resource_type" "resource_name" {
  # Resource arguments
  argument1 = "value1"
  argument2 = "value2"
  
  # Nested blocks
  block_name {
    nested_argument = "value"
  }
}
```

### Resource Components

1. **Resource Type**: The type of resource (e.g., `aws_instance`, `azurerm_virtual_machine`)
2. **Resource Name**: A local identifier (unique within the configuration)
3. **Arguments**: Configuration values specific to the resource
4. **Blocks**: Nested configuration structures

### Example: AWS EC2 Instance

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  vpc_security_group_ids = [aws_security_group.web.id]
  subnet_id             = aws_subnet.public.id
  
  user_data = <<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
  EOF
  
  tags = {
    Name        = "WebServer"
    Environment = "Production"
    ManagedBy   = "Terraform"
  }
}
```

### Resource Dependencies

Terraform automatically detects dependencies through resource references:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id  # Dependency on VPC
  cidr_block = "10.0.1.0/24"
}

resource "aws_instance" "web" {
  subnet_id = aws_subnet.public.id  # Dependency on subnet
  # ...
}
```

### Explicit Dependencies

Use `depends_on` for hidden dependencies:

```hcl
resource "aws_instance" "web" {
  # ...
  depends_on = [aws_iam_role_policy.example]
}
```

### Resource Meta-Arguments

#### count

Create multiple instances:

```hcl
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "WebServer-${count.index + 1}"
  }
}
```

Access: `aws_instance.web[0]`, `aws_instance.web[1]`, etc.

#### for_each

Create resources from a map or set:

```hcl
resource "aws_instance" "web" {
  for_each = {
    web1 = "us-east-1a"
    web2 = "us-east-1b"
  }
  
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  availability_zone = each.value
  
  tags = {
    Name = each.key
  }
}
```

Access: `aws_instance.web["web1"]`, `aws_instance.web["web2"]`

#### lifecycle

Control resource lifecycle:

```hcl
resource "aws_instance" "web" {
  # ...
  
  lifecycle {
    create_before_destroy = true
    prevent_destroy       = false
    ignore_changes        = [tags]
  }
}
```

#### provider

Specify which provider instance to use:

```hcl
resource "aws_instance" "web" {
  provider = aws.us_east
  # ...
}
```

## Data Sources

### What is a Data Source?

A **data source** allows Terraform to fetch information about existing resources that are not managed by Terraform. Unlike resources, data sources are read-only.

### Data Source Syntax

```hcl
data "data_source_type" "data_source_name" {
  # Arguments to query the data source
  filter {
    name   = "tag:Name"
    values = ["existing-instance"]
  }
}

# Use the data source
resource "aws_instance" "new" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"
}
```

### Common Data Sources

```hcl
# Get AMI ID
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical
  
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

# Get availability zones
data "aws_availability_zones" "available" {
  state = "available"
}

# Get current AWS caller identity
data "aws_caller_identity" "current" {}

# Get VPC information
data "aws_vpc" "existing" {
  id = "vpc-12345678"
}
```

## State

### What is Terraform State?

Terraform **state** is a file (or database) that maps your configuration to real-world resources. It tracks:
- Which resources exist
- Resource attributes and metadata
- Dependencies between resources
- Resource metadata for performance

### State File Location

By default, state is stored locally in `terraform.tfstate`:

```
terraform.tfstate      # Current state
terraform.tfstate.backup  # Previous state backup
```

### Why State is Important

1. **Performance**: Terraform can query state instead of APIs
2. **Dependency Mapping**: Understands relationships between resources
3. **Resource Tracking**: Knows which resources it manages
4. **Incremental Updates**: Only modifies changed resources

### State File Structure

```json
{
  "version": 4,
  "terraform_version": "1.6.0",
  "resources": [
    {
      "type": "aws_instance",
      "name": "web",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "attributes": {
            "ami": "ami-0c55b159cbfafe1f0",
            "id": "i-1234567890abcdef0",
            "instance_type": "t2.micro"
          }
        }
      ]
    }
  ]
}
```

### Remote State

Store state remotely for team collaboration:

#### Backend Configuration

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-lock"
  }
}
```

#### Common Backends

- **S3**: AWS S3 with DynamoDB for locking
- **Azure Storage**: Azure Blob Storage
- **GCS**: Google Cloud Storage
- **Terraform Cloud**: HashiCorp's managed service
- **Consul**: HashiCorp Consul
- **etcd**: Distributed key-value store

### State Locking

Prevents concurrent modifications:

```hcl
terraform {
  backend "s3" {
    # ...
    dynamodb_table = "terraform-locks"  # Enables locking
  }
}
```

### State Commands

```bash
# Show current state
terraform show

# List resources in state
terraform state list

# Show specific resource
terraform state show aws_instance.web

# Move resource (rename in state)
terraform state mv aws_instance.old aws_instance.new

# Remove resource from state (doesn't destroy it)
terraform state rm aws_instance.web

# Import existing resource into state
terraform import aws_instance.web i-1234567890abcdef0
```

### State Best Practices

1. **Never commit state files** to version control (add to `.gitignore`)
2. **Use remote backends** for team collaboration
3. **Enable state locking** to prevent conflicts
4. **Backup state files** regularly
5. **Use workspaces** for environment separation
6. **Encrypt sensitive data** in state files

## Resource Lifecycle

### Creation

1. Terraform reads configuration
2. Compares with state
3. Identifies resources to create
4. Creates resources in dependency order
5. Updates state with new resources

### Updates

1. Terraform detects configuration changes
2. Determines which resources need updates
3. Updates resources (may require destroy/recreate)
4. Updates state

### Destruction

1. Terraform identifies resources to destroy
2. Destroys resources in reverse dependency order
3. Removes resources from state

## Summary

- **Providers**: Plugins that interact with cloud APIs
- **Resources**: Infrastructure components Terraform manages
- **Data Sources**: Read-only queries for existing resources
- **State**: Tracks mapping between configuration and real resources
- **Dependencies**: Automatically detected through resource references
- **Meta-arguments**: `count`, `for_each`, `lifecycle`, `provider` control resource behavior

Understanding these core concepts is essential for working with Terraform effectively.

