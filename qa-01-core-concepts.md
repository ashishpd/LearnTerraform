# Q&A: Core Concepts

## Question 1

What is the primary purpose of Terraform state?

A. To store variable values
B. To map configuration to real-world resources
C. To cache provider plugins
D. To store module source code

**Answer: B**

**Explanation:** Terraform state is a file that maps your configuration to real-world resources. It tracks which resources exist, their attributes, and dependencies.

---

## Question 2

Which command initializes a Terraform working directory?

A. `terraform init`
B. `terraform plan`
C. `terraform apply`
D. `terraform validate`

**Answer: A**

**Explanation:** `terraform init` initializes a working directory containing Terraform configuration files by downloading providers and modules.

---

## Question 3

What is a provider in Terraform?

A. A cloud service like AWS or Azure
B. A plugin that interacts with cloud APIs
C. A variable type
D. A module registry

**Answer: B**

**Explanation:** A provider is a plugin that Terraform uses to interact with APIs of cloud platforms, SaaS providers, and other services.

---

## Question 4

Which of the following is NOT a valid resource block syntax?

A. `resource "aws_instance" "web" {}`
B. `resource "aws_instance" web {}`
C. `resource aws_instance "web" {}`
D. Both B and C

**Answer: D**

**Explanation:** Resource blocks require quotes around both the resource type and name: `resource "resource_type" "resource_name" {}`

---

## Question 5

What happens when you run `terraform plan`?

A. It creates all resources
B. It shows what changes will be made
C. It destroys all resources
D. It validates the configuration

**Answer: B**

**Explanation:** `terraform plan` creates an execution plan, showing what actions Terraform will take to reach the desired state.

---

## Question 6

Which file extension is used for Terraform configuration files?

A. `.yaml`
B. `.json`
C. `.tf`
D. `.hcl`

**Answer: C**

**Explanation:** Terraform configuration files use the `.tf` extension. While Terraform uses HCL (HashiCorp Configuration Language), the file extension is `.tf`.

---

## Question 7

What is the difference between a resource and a data source?

A. Resources are read-only, data sources create resources
B. Resources create/modify infrastructure, data sources query existing resources
C. There is no difference
D. Resources are for variables, data sources are for outputs

**Answer: B**

**Explanation:** Resources create, modify, or destroy infrastructure. Data sources are read-only queries for existing resources not managed by Terraform.

---

## Question 8

Which command applies the changes shown in a plan?

A. `terraform plan -apply`
B. `terraform apply`
C. `terraform execute`
D. `terraform run`

**Answer: B**

**Explanation:** `terraform apply` executes the actions proposed in a Terraform plan to create, modify, or destroy infrastructure.

---

## Question 9

What is the default workspace name in Terraform?

A. `main`
B. `default`
C. `production`
D. `workspace-1`

**Answer: B**

**Explanation:** The default workspace is called `default`. If you never explicitly create or switch workspaces, you're always in the `default` workspace.

---

## Question 10

Which of the following is a valid way to reference a resource attribute?

A. `aws_instance.web.id`
B. `resource.aws_instance.web.id`
C. `var.aws_instance.web.id`
D. `data.aws_instance.web.id`

**Answer: A**

**Explanation:** Resource attributes are referenced using the format `resource_type.resource_name.attribute`.

---

## Question 11

What does `terraform destroy` do?

A. Deletes the state file
B. Removes all resources managed by Terraform
C. Removes only unused resources
D. Backs up the state file

**Answer: B**

**Explanation:** `terraform destroy` removes all resources defined in the configuration that are tracked in the state.

---

## Question 12

Which block is used to configure a provider?

A. `provider "aws" {}`
B. `configure "aws" {}`
C. `plugin "aws" {}`
D. `resource "provider" "aws" {}`

**Answer: A**

**Explanation:** Provider blocks configure providers: `provider "provider_name" {}`

---

## Question 13

What is the purpose of the `terraform` block?

A. To define resources
B. To configure Terraform settings and required providers
C. To define variables
D. To configure outputs

**Answer: B**

**Explanation:** The `terraform` block configures Terraform settings, required providers, and backend configuration.

---

## Question 14

Which command validates Terraform configuration files?

A. `terraform check`
B. `terraform validate`
C. `terraform verify`
D. `terraform lint`

**Answer: B**

**Explanation:** `terraform validate` checks whether the configuration is valid.

---

## Question 15

What is idempotency in Terraform?

A. Running the same configuration multiple times produces the same result
B. Each run creates new resources
C. Resources can only be created once
D. State files are immutable

**Answer: A**

**Explanation:** Idempotency means running the same configuration multiple times produces the same result without creating duplicate resources.

---

## Question 16

Which meta-argument allows you to create multiple instances of a resource?

A. `for_each`
B. `count`
C. Both A and B
D. `multiple`

**Answer: C**

**Explanation:** Both `count` and `for_each` can create multiple instances. `count` uses a number, `for_each` uses a map or set.

---

## Question 17

What is the correct syntax for a variable declaration?

A. `variable instance_type {}`
B. `variable "instance_type" {}`
C. `var instance_type {}`
D. `variable(instance_type) {}`

**Answer: B**

**Explanation:** Variable blocks require quotes around the variable name: `variable "variable_name" {}`

---

## Question 18

Which command shows the current state of resources?

A. `terraform state`
B. `terraform show`
C. `terraform status`
D. `terraform list`

**Answer: B**

**Explanation:** `terraform show` displays the current state in a human-readable format.

---

## Question 19

What does the `required_providers` block specify?

A. The resources to create
B. The providers and their versions
C. The variables to use
D. The outputs to generate

**Answer: B**

**Explanation:** The `required_providers` block specifies which providers are required and their version constraints.

---

## Question 20

Which of the following is a valid backend type?

A. `s3`
B. `azurerm`
C. `gcs`
D. All of the above

**Answer: D**

**Explanation:** All listed options are valid backend types. S3 for AWS, azurerm for Azure, and gcs for Google Cloud Storage.

---

## Question 21

What is the purpose of `depends_on`?

A. To create explicit dependencies between resources
B. To delete resources in order
C. To import resources
D. To validate dependencies

**Answer: A**

**Explanation:** `depends_on` creates explicit dependencies when Terraform cannot automatically detect them through resource references.

---

## Question 22

Which command formats Terraform configuration files?

A. `terraform format`
B. `terraform fmt`
C. `terraform style`
D. `terraform prettify`

**Answer: B**

**Explanation:** `terraform fmt` rewrites Terraform configuration files to a canonical format and style.

---

## Question 23

What is the default location of the Terraform state file?

A. `~/.terraform/state`
B. `terraform.tfstate` in the current directory
C. `state/terraform.tfstate`
D. Remote backend only

**Answer: B**

**Explanation:** By default, Terraform stores state locally in `terraform.tfstate` in the current working directory.

---

## Question 24

Which lifecycle rule prevents a resource from being destroyed?

A. `prevent_destroy = true`
B. `prevent_destroy = false`
C. `ignore_destroy = true`
D. `block_destroy = true`

**Answer: A**

**Explanation:** `prevent_destroy = true` in a `lifecycle` block prevents the resource from being destroyed.

---

## Question 25

What is the correct way to reference a variable value?

A. `variable.instance_type`
B. `var.instance_type`
C. `vars.instance_type`
D. `$instance_type`

**Answer: B**

**Explanation:** Variables are referenced using `var.variable_name`.

