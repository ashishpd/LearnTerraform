# Q&A: Modules and Workspaces

## Question 1

What is a module in Terraform?

A. A provider plugin
B. A container for multiple related resources
C. A variable type
D. A state file

**Answer: B**

**Explanation:** A module is a container for multiple related resources that are used together, allowing you to organize and reuse configuration.

---

## Question 2

Which of the following is a valid module source?

A. Local path: `./modules/vpc`
B. GitHub: `github.com/org/module`
C. Terraform Registry: `terraform-aws-modules/vpc/aws`
D. All of the above

**Answer: D**

**Explanation:** Terraform supports multiple module sources including local paths, Git repositories, Terraform Registry, HTTP URLs, and S3 buckets.

---

## Question 3

What command must you run after adding or changing a module source?

A. `terraform plan`
B. `terraform init`
C. `terraform apply`
D. `terraform validate`

**Answer: B**

**Explanation:** `terraform init` downloads modules and updates the `.terraform` directory when module sources are added or changed.

---

## Question 4

How do you reference a module output?

A. `module.module_name.output_name`
B. `output.module_name.output_name`
C. `var.module_name.output_name`
D. `module_name.output_name`

**Answer: A**

**Explanation:** Module outputs are referenced using `module.module_name.output_name`.

---

## Question 5

Which workspace is the default in Terraform?

A. `main`
B. `default`
C. `production`
D. `workspace-1`

**Answer: B**

**Explanation:** The default workspace is called `default`. If you never explicitly create or switch workspaces, you're always in the `default` workspace.

---

## Question 6

Which command creates a new workspace?

A. `terraform workspace create dev`
B. `terraform workspace new dev`
C. `terraform workspace add dev`
D. `terraform workspace make dev`

**Answer: B**

**Explanation:** `terraform workspace new <name>` creates a new workspace.

---

## Question 7

How do you get the current workspace name in configuration?

A. `workspace.current`
B. `terraform.workspace`
C. `current.workspace`
D. `var.workspace`

**Answer: B**

**Explanation:** `terraform.workspace` returns the name of the currently selected workspace.

---

## Question 8

What is the main difference between workspaces and separate directories?

A. Workspaces use different configurations
B. Separate directories provide complete isolation
C. There is no difference
D. Workspaces are for modules only

**Answer: B**

**Explanation:** Separate directories provide complete isolation with different configurations, while workspaces use the same configuration but different state files.

---

## Question 9

Which module source format is used for Terraform Registry modules?

A. `registry.terraform.io/org/module`
B. `terraform-aws-modules/vpc/aws`
C. `hashicorp/vpc/aws`
D. Both A and B

**Answer: B**

**Explanation:** Terraform Registry modules use the format `namespace/name/provider` (e.g., `terraform-aws-modules/vpc/aws`).

---

## Question 10

What happens to state files when using workspaces?

A. All workspaces share one state file
B. Each workspace has its own state file
C. State files are not used with workspaces
D. Only the default workspace has a state file

**Answer: B**

**Explanation:** Each workspace maintains its own state file, stored in `terraform.tfstate.d/<workspace>/terraform.tfstate`.

---

## Question 11

Which command switches to a different workspace?

A. `terraform workspace switch dev`
B. `terraform workspace select dev`
C. `terraform workspace use dev`
D. `terraform workspace change dev`

**Answer: B**

**Explanation:** `terraform workspace select <name>` switches to the specified workspace.

---

## Question 12

How do you pass variables to a module?

A. Using the `variables` block
B. Using arguments in the module block
C. Using environment variables
D. Using the `-var` flag

**Answer: B**

**Explanation:** Variables are passed to modules as arguments in the module block: `module "vpc" { source = "..."; vpc_cidr = "10.0.0.0/16" }`

---

## Question 13

What is the recommended approach for managing production environments?

A. Use workspaces
B. Use separate directories
C. Use local state
D. Use modules only

**Answer: B**

**Explanation:** Separate directories are recommended for production environments as they provide complete isolation and reduce the risk of applying to the wrong environment.

---

## Question 14

Which command lists all workspaces?

A. `terraform workspace list`
B. `terraform workspace show`
C. `terraform workspace ls`
D. `terraform list workspaces`

**Answer: A**

**Explanation:** `terraform workspace list` displays all available workspaces with an asterisk (*) marking the current one.

---

## Question 15

What is a root module?

A. A module in the root directory
B. The directory where you run terraform commands
C. A module without dependencies
D. A module published to the registry

**Answer: B**

**Explanation:** The root module is the directory where you run `terraform` commands. All `.tf` files in the current directory are part of the root module.

---

## Question 16

How do you specify a module version from Terraform Registry?

A. `version = "~> 5.0"`
B. `version = "5.0"`
C. `tag = "v5.0"`
D. `ref = "v5.0"`

**Answer: A**

**Explanation:** Registry modules use the `version` argument with version constraints: `version = "~> 5.0"` means >= 5.0 and < 6.0.

---

## Question 17

What happens when you delete a workspace?

A. All resources are destroyed
B. Only the state file is deleted
C. Resources and state are deleted
D. Nothing happens

**Answer: B**

**Explanation:** Deleting a workspace only removes the state file. Resources are not destroyed unless you run `terraform destroy` first.

---

## Question 18

Which module source format is used for Git repositories?

A. `git::https://github.com/org/module.git`
B. `github.com/org/module`
C. `git@github.com:org/module.git`
D. Both A and C

**Answer: A**

**Explanation:** Git module sources use the format `git::<URL>?ref=<branch/tag>`. SSH URLs are also supported but use the same `git::` prefix.

---

## Question 19

How do you use workspace-specific values in configuration?

A. `workspace.name`
B. `terraform.workspace`
C. `var.workspace`
D. `env.workspace`

**Answer: B**

**Explanation:** `terraform.workspace` returns the current workspace name, which can be used in conditionals and lookups.

---

## Question 20

What is the purpose of module composition?

A. To combine multiple modules
B. To split modules into smaller pieces
C. To version modules
D. To encrypt modules

**Answer: A**

**Explanation:** Module composition allows you to combine multiple modules to build complex infrastructure from simpler, reusable modules.

---

## Question 21

Which command shows the current workspace?

A. `terraform workspace current`
B. `terraform workspace show`
C. `terraform workspace status`
D. `terraform show workspace`

**Answer: B**

**Explanation:** `terraform workspace show` displays the name of the currently selected workspace.

---

## Question 22

What is the correct syntax for a local module source?

A. `source = "./modules/vpc"`
B. `source = "modules/vpc"`
C. `source = "/modules/vpc"`
D. All of the above

**Answer: A**

**Explanation:** Local module sources use relative paths with `./` prefix: `source = "./modules/vpc"` or `source = "../modules/vpc"`.

---

## Question 23

Can modules call other modules?

A. Yes, modules can call other modules
B. No, modules cannot call other modules
C. Only root modules can call modules
D. Only published modules can call modules

**Answer: A**

**Explanation:** Modules can call other modules, allowing you to build complex, nested module structures.

---

## Question 24

What happens to the state key when using workspaces with a remote backend?

A. The workspace name is prepended
B. The workspace name is appended
C. The workspace name replaces the key
D. Workspaces don't affect the key

**Answer: A**

**Explanation:** With workspaces, the state key becomes `env:/<workspace>/<key>`. For example, `env:/dev/terraform.tfstate`.

---

## Question 25

Which best practice should you follow when creating modules?

A. Make modules as large as possible
B. Include hardcoded values
C. Document modules with README files
D. Avoid using variables

**Answer: C**

**Explanation:** Modules should be documented with README files explaining usage, inputs, and outputs. They should also be flexible with variables and kept focused on a single responsibility.

