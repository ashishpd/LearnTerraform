# Configuration Syntax: HCL (HashiCorp Configuration Language)

## Introduction to HCL

Terraform uses **HCL (HashiCorp Configuration Language)**, a declarative language designed for infrastructure configuration. HCL is both human-readable and machine-friendly, supporting JSON syntax as well.

## File Organization

### File Extensions

- `.tf` - Terraform configuration files
- `.tfvars` - Variable definition files
- `.tfstate` - State files (should not be edited manually)
- `.tfstate.backup` - State backup files

### File Naming Conventions

While Terraform doesn't require specific names, common conventions include:

```
main.tf          # Primary configuration
variables.tf     # Variable declarations
outputs.tf       # Output definitions
providers.tf     # Provider configuration
terraform.tf     # Terraform settings and backend
```

## Basic Syntax

### Comments

```hcl
# Single-line comment

# Multi-line comments
# are done with
# multiple # symbols

/*
  Block comments (in newer Terraform versions)
  can span multiple lines
*/
```

### Values and Types

#### Primitive Types

```hcl
# String
name = "hello"
path = "/usr/bin"

# Number (integer or float)
count = 5
price = 9.99

# Boolean
enabled = true
disabled = false

# Null
value = null
```

#### String Interpolation

```hcl
name = "world"
greeting = "Hello, ${name}!"  # "Hello, world!"

# Multi-line strings
user_data = <<-EOF
  #!/bin/bash
  echo "Hello from Terraform"
EOF

# Heredoc syntax
script = <<EOF
#!/bin/bash
echo "Script content"
EOF
```

### Lists and Maps

```hcl
# List (array)
availability_zones = ["us-east-1a", "us-east-1b", "us-east-1c"]
ports = [80, 443, 8080]

# Map (object)
tags = {
  Name        = "MyResource"
  Environment = "Production"
  ManagedBy   = "Terraform"
}

# Accessing list elements
first_az = var.availability_zones[0]

# Accessing map values
name_tag = var.tags["Name"]
# or
name_tag = var.tags.Name
```

### Complex Types

```hcl
# List of maps
users = [
  {
    name = "alice"
    age  = 30
  },
  {
    name = "bob"
    age  = 25
  }
]

# Map of lists
subnets = {
  public  = ["10.0.1.0/24", "10.0.2.0/24"]
  private = ["10.0.10.0/24", "10.0.20.0/24"]
}
```

## Blocks

### Block Structure

```hcl
block_type "label1" "label2" {
  # Block body
  argument = "value"
  
  nested_block {
    nested_argument = "value"
  }
}
```

### Common Blocks

#### Terraform Block

```hcl
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  
  backend "s3" {
    bucket = "my-state-bucket"
    key    = "terraform.tfstate"
  }
}
```

#### Provider Block

```hcl
provider "aws" {
  region = "us-east-1"
  profile = "default"
}
```

#### Resource Block

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "WebServer"
  }
}
```

#### Variable Block

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
  
  validation {
    condition     = contains(["t2.micro", "t2.small", "t2.medium"], var.instance_type)
    error_message = "Instance type must be t2.micro, t2.small, or t2.medium."
  }
}
```

#### Output Block

```hcl
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web.id
  sensitive   = false
}
```

#### Data Source Block

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-*-amd64-server-*"]
  }
}
```

#### Module Block

```hcl
module "vpc" {
  source = "./modules/vpc"
  
  vpc_cidr = "10.0.0.0/16"
  environment = "production"
}
```

## Expressions

### Arithmetic Operations

```hcl
count = 2 + 3          # 5
total = 10 - 4         # 6
area = 5 * 5           # 25
half = 10 / 2          # 5
remainder = 10 % 3     # 1
```

### Logical Operations

```hcl
enabled = true && false  # false
enabled = true || false  # true
enabled = !false         # true
```

### Comparison Operations

```hcl
equal = 5 == 5          # true
not_equal = 5 != 3      # true
greater = 10 > 5        # true
less = 3 < 5            # true
greater_equal = 5 >= 5  # true
less_equal = 3 <= 5     # true
```

### Conditional Expressions

```hcl
# Ternary operator
instance_type = var.environment == "prod" ? "t3.large" : "t2.micro"

# Nested conditionals
count = var.create_resource ? 1 : 0
```

### Functions

Terraform provides many built-in functions:

#### String Functions

```hcl
# Concatenation
full_name = "${var.first_name}-${var.last_name}"

# Upper/Lower case
upper_name = upper(var.name)
lower_name = lower(var.name)

# Substring
short_name = substr(var.name, 0, 5)

# Replace
new_string = replace(var.string, "old", "new")

# Split
parts = split(",", "a,b,c")  # ["a", "b", "c"]

# Join
joined = join("-", ["a", "b", "c"])  # "a-b-c"
```

#### Numeric Functions

```hcl
# Maximum/Minimum
max_value = max(1, 5, 3)  # 5
min_value = min(1, 5, 3)  # 1

# Absolute value
abs_value = abs(-5)  # 5

# Ceiling/Floor
ceil_value = ceil(4.3)    # 5
floor_value = floor(4.7)  # 4
```

#### Collection Functions

```hcl
# Length
list_length = length(var.items)

# Contains
has_item = contains(var.list, "item")

# Keys/Values
map_keys = keys(var.map)
map_values = values(var.map)

# Lookup
value = lookup(var.map, "key", "default")

# Element
first = element(var.list, 0)
```

#### Type Conversion

```hcl
# Convert to string
str = tostring(123)  # "123"

# Convert to number
num = tonumber("123")  # 123

# Convert to list
list = tolist(var.set)

# Convert to map
map = tomap(var.object)
```

#### Date and Time

```hcl
# Current timestamp
now = timestamp()

# Format timestamp
formatted = formatdate("YYYY-MM-DD", timestamp())
```

#### File Functions

```hcl
# Read file
content = file("${path.module}/script.sh")

# Read file as base64
encoded = filebase64("${path.module}/file.txt")

# Template file
rendered = templatefile("${path.module}/template.tpl", {
  name = "World"
})
```

## References

### Resource References

```hcl
resource "aws_instance" "web" {
  # ...
}

# Reference resource attributes
instance_id = aws_instance.web.id
private_ip = aws_instance.web.private_ip
tags = aws_instance.web.tags
```

### Variable References

```hcl
variable "region" {
  type = string
}

# Reference variable
provider "aws" {
  region = var.region
}
```

### Data Source References

```hcl
data "aws_ami" "ubuntu" {
  # ...
}

# Reference data source
resource "aws_instance" "web" {
  ami = data.aws_ami.ubuntu.id
}
```

### Output References

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

# In another module or root
instance_id = module.vpc.instance_id
```

### Path References

```hcl
# Current file's directory
path.module

# Root module directory
path.root

# Current working directory
path.cwd
```

## Dynamic Blocks

Create multiple nested blocks dynamically:

```hcl
resource "aws_security_group" "web" {
  name = "web-sg"
  
  dynamic "ingress" {
    for_each = var.ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

## Splat Expressions

Access attributes from multiple resources:

```hcl
# Get all IDs from a resource with count
all_ids = aws_instance.web[*].id

# Get all IDs from a resource with for_each
all_ids = [for instance in aws_instance.web : instance.id]

# Get specific attribute from all
all_ips = aws_instance.web[*].private_ip
```

## For Expressions

Transform and filter collections:

```hcl
# Transform list
doubled = [for x in var.numbers : x * 2]

# Transform map
uppercased = { for k, v in var.map : k => upper(v) }

# Filter
evens = [for x in var.numbers : x if x % 2 == 0]

# Conditional transformation
result = [for x in var.items : x > 5 ? x * 2 : x]
```

## JSON Syntax

Terraform also supports JSON syntax:

```json
{
  "terraform": {
    "required_providers": {
      "aws": {
        "source": "hashicorp/aws",
        "version": "~> 5.0"
      }
    }
  },
  "resource": {
    "aws_instance": {
      "web": {
        "ami": "ami-0c55b159cbfafe1f0",
        "instance_type": "t2.micro"
      }
    }
  }
}
```

## Best Practices

1. **Use meaningful names**: Clear, descriptive resource and variable names
2. **Organize files logically**: Group related resources
3. **Use variables**: Avoid hardcoding values
4. **Add descriptions**: Document variables, outputs, and resources
5. **Format code**: Run `terraform fmt` to format code
6. **Validate syntax**: Run `terraform validate` before applying
7. **Use consistent indentation**: 2 spaces is common
8. **Avoid deep nesting**: Keep configuration readable

## Summary

- **HCL**: Terraform's configuration language
- **Blocks**: Define providers, resources, variables, etc.
- **Expressions**: Compute values using functions and operators
- **References**: Access values from resources, variables, and data sources
- **Dynamic Blocks**: Create nested blocks programmatically
- **For Expressions**: Transform and filter collections
- **JSON**: Alternative syntax supported by Terraform

Mastering HCL syntax is essential for writing effective Terraform configurations.

