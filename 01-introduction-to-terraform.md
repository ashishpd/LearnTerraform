# Introduction to Terraform

## What is Terraform?

Terraform is an **Infrastructure as Code (IaC)** tool developed by HashiCorp that allows you to define, provision, and manage cloud infrastructure using declarative configuration files. Instead of manually clicking through cloud provider consoles or writing custom scripts, you describe your desired infrastructure state in code, and Terraform handles the creation, modification, and deletion of resources.

## Key Characteristics

### 1. **Declarative Configuration**
- You describe **what** you want, not **how** to create it
- Terraform figures out the steps needed to reach the desired state
- Example: "I want 3 web servers" rather than "create server 1, then server 2, then server 3"

### 2. **Multi-Cloud Support**
- Works with AWS, Azure, GCP, and many other providers
- Can manage resources across multiple clouds simultaneously
- Provider-agnostic approach with consistent syntax

### 3. **State Management**
- Terraform maintains a state file that tracks all managed resources
- Enables Terraform to understand what already exists
- Allows for incremental updates and resource dependencies

### 4. **Idempotency**
- Running the same configuration multiple times produces the same result
- Safe to run repeatedly without creating duplicate resources
- Terraform compares desired state with current state

## Why Use Terraform?

### Benefits

1. **Version Control**: Infrastructure code can be versioned, reviewed, and audited
2. **Reproducibility**: Same configuration produces identical infrastructure every time
3. **Collaboration**: Teams can work together on infrastructure changes
4. **Documentation**: Code serves as living documentation of your infrastructure
5. **Disaster Recovery**: Infrastructure can be quickly recreated from code
6. **Cost Management**: Easier to track and optimize resource usage
7. **Compliance**: Infrastructure changes go through review processes

### Use Cases

- **Cloud Resource Provisioning**: Create VPCs, compute instances, databases, etc.
- **Multi-Environment Management**: Dev, staging, and production environments
- **Application Deployment**: Infrastructure for applications and services
- **Disaster Recovery**: Automated infrastructure restoration
- **Compliance and Governance**: Standardized infrastructure configurations

## How Terraform Works

### The Terraform Workflow

1. **Write Configuration**: Create `.tf` files describing your infrastructure
2. **Initialize**: Run `terraform init` to download providers and modules
3. **Plan**: Run `terraform plan` to preview changes
4. **Apply**: Run `terraform apply` to create/modify resources
5. **Destroy**: Run `terraform destroy` to remove resources (optional)

### Core Components

- **Configuration Files**: `.tf` files written in HCL (HashiCorp Configuration Language)
- **Providers**: Plugins that interact with cloud APIs (AWS, Azure, etc.)
- **Resources**: The infrastructure components you want to manage
- **State**: A file tracking the current state of managed resources
- **Modules**: Reusable configuration packages

## Terraform vs. Other Tools

### Terraform vs. CloudFormation (AWS)
- **Terraform**: Multi-cloud, open-source, declarative
- **CloudFormation**: AWS-only, JSON/YAML, AWS-native

### Terraform vs. Ansible
- **Terraform**: Infrastructure provisioning, stateful, declarative
- **Ansible**: Configuration management, agentless, procedural/declarative

### Terraform vs. Pulumi
- **Terraform**: HCL syntax, state-based
- **Pulumi**: General-purpose languages (Python, TypeScript, etc.), state-based

## Installation

### Prerequisites
- No specific prerequisites, but familiarity with:
  - Command-line interface (CLI)
  - Cloud provider concepts
  - YAML/JSON (helpful but not required)

### Installation Methods

#### macOS (Homebrew)
```bash
brew install terraform
```

#### Linux
```bash
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/
```

#### Windows
Download from [terraform.io/downloads](https://www.terraform.io/downloads) or use Chocolatey:
```bash
choco install terraform
```

### Verify Installation
```bash
terraform version
```

## Your First Terraform Configuration

Let's create a simple example:

```hcl
# provider.tf
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# main.tf
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "MyFirstTerraformInstance"
  }
}
```

### Running Your First Configuration

```bash
# Initialize Terraform
terraform init

# Preview changes
terraform plan

# Apply changes
terraform apply

# Destroy resources
terraform destroy
```

## Key Terminology

- **Provider**: A plugin that Terraform uses to interact with a cloud or service API
- **Resource**: A component of your infrastructure (e.g., an EC2 instance, S3 bucket)
- **Data Source**: Read-only information about existing resources
- **Variable**: Input values that parameterize your configuration
- **Output**: Values exported from your configuration
- **Module**: A reusable package of Terraform configurations
- **State**: The mapping between your configuration and real-world resources
- **Workspace**: An isolated state environment (different from Terraform Cloud workspaces)

## Next Steps

Now that you understand the basics, proceed to:
- **02-core-concepts.md**: Deep dive into providers, resources, and state
- **03-configuration-syntax.md**: Learn HCL syntax and structure
- **04-variables-and-outputs.md**: Parameterize your configurations

## Summary

Terraform is a powerful IaC tool that enables you to:
- Define infrastructure as code
- Manage resources across multiple cloud providers
- Maintain infrastructure state
- Collaborate on infrastructure changes
- Automate infrastructure lifecycle management

The declarative approach means you focus on **what** you want, and Terraform handles **how** to achieve it.

