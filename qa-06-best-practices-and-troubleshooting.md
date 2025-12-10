# Q&A: Best Practices and Troubleshooting

## Question 1

Which file should NEVER be committed to version control?

A. `main.tf`
B. `variables.tf`
C. `terraform.tfstate`
D. `outputs.tf`

**Answer: C**

**Explanation:** State files (`.tfstate`) should never be committed as they contain sensitive information and can cause conflicts. Add them to `.gitignore`.

---

## Question 2

What is the recommended approach for managing production environments?

A. Use local state
B. Use workspaces with local state
C. Use separate directories with remote state
D. Use the default workspace

**Answer: C**

**Explanation:** Separate directories with remote state provide complete isolation and reduce the risk of applying to the wrong environment.

---

## Question 3

Which command should you always run before `terraform apply`?

A. `terraform init`
B. `terraform plan`
C. `terraform validate`
D. `terraform fmt`

**Answer: B**

**Explanation:** Always run `terraform plan` before `terraform apply` to review what changes will be made.

---

## Question 4

What is the purpose of version constraints in the `required_providers` block?

A. To lock provider versions
B. To ensure compatibility
C. To prevent breaking changes
D. All of the above

**Answer: D**

**Explanation:** Version constraints ensure you use compatible provider versions and prevent unexpected breaking changes.

---

## Question 5

Which best practice helps avoid hardcoding values?

A. Using variables
B. Using outputs
C. Using modules
D. Using workspaces

**Answer: A**

**Explanation:** Variables allow you to parameterize configurations, avoiding hardcoded values and making configurations reusable.

---

## Question 6

What should you always include in variable and output blocks?

A. `type`
B. `description`
C. `default`
D. All of the above

**Answer: B**

**Explanation:** While `type` is often required and `default` is optional, `description` should always be included to document what the variable/output is for.

---

## Question 7

Which lifecycle rule should you use for resources that can't be replaced in-place?

A. `prevent_destroy = true`
B. `create_before_destroy = true`
C. `ignore_changes = [...]`
D. `replace_in_place = false`

**Answer: B**

**Explanation:** `create_before_destroy = true` ensures a new resource is created before the old one is destroyed, preventing downtime for resources that can't be replaced in-place.

---

## Question 8

What is the purpose of tagging resources?

A. To organize resources
B. To track costs
C. To apply policies
D. All of the above

**Answer: D**

**Explanation:** Tags help organize resources, track costs, apply policies, and manage resources across environments.

---

## Question 9

Which command formats Terraform configuration files?

A. `terraform format`
B. `terraform fmt`
C. `terraform style`
D. `terraform prettify`

**Answer: B**

**Explanation:** `terraform fmt` rewrites Terraform configuration files to a canonical format and style.

---

## Question 10

What should you do if state is locked?

A. Force unlock immediately
B. Wait for the lock to release
C. Delete the lock file
D. Ignore the lock

**Answer: B**

**Explanation:** If state is locked, wait for the operation to complete. Only use `terraform force-unlock` if you're certain no other operation is running.

---

## Question 11

Which best practice helps with code reusability?

A. Using modules
B. Using variables
C. Using outputs
D. All of the above

**Answer: D**

**Explanation:** Modules, variables, and outputs all contribute to creating reusable, maintainable Terraform configurations.

---

## Question 12

What should you do if a resource was deleted outside of Terraform?

A. Run `terraform apply` to recreate it
B. Run `terraform state rm` to remove it from state
C. Run `terraform import` to re-import it
D. Run `terraform refresh` to update state

**Answer: B**

**Explanation:** If a resource was deleted outside Terraform, use `terraform state rm` to remove it from state, then decide whether to recreate it or remove it from configuration.

---

## Question 13

Which file should contain provider configuration?

A. `main.tf`
B. `providers.tf`
C. `variables.tf`
D. Any `.tf` file

**Answer: D**

**Explanation:** Terraform reads all `.tf` files in a directory. While `providers.tf` is a common convention, provider configuration can be in any `.tf` file.

---

## Question 14

What is the purpose of input validation in variables?

A. To ensure correct values
B. To prevent errors
C. To provide better error messages
D. All of the above

**Answer: D**

**Explanation:** Variable validation ensures values meet requirements, prevents errors, and provides clear error messages when validation fails.

---

## Question 15

Which command validates Terraform configuration syntax?

A. `terraform check`
B. `terraform validate`
C. `terraform verify`
D. `terraform lint`

**Answer: B**

**Explanation:** `terraform validate` checks whether the configuration is syntactically valid and internally consistent.

---

## Question 16

What should you use `locals` for?

A. To avoid repetition
B. To compute values
C. To organize complex expressions
D. All of the above

**Answer: D**

**Explanation:** `locals` help avoid repetition, compute values once, and organize complex expressions for better readability.

---

## Question 17

Which best practice helps prevent applying to the wrong environment?

A. Using workspaces
B. Using separate directories
C. Using CI/CD pipelines
D. All of the above

**Answer: D**

**Explanation:** Workspaces, separate directories, and CI/CD pipelines all help prevent accidental changes to the wrong environment.

---

## Question 18

What should you do if `terraform plan` shows unexpected changes?

A. Apply immediately
B. Review the changes carefully
C. Ignore the changes
D. Delete the state file

**Answer: B**

**Explanation:** Always review unexpected changes in `terraform plan` before applying. Investigate why changes are proposed.

---

## Question 19

Which best practice helps with team collaboration?

A. Using remote state
B. Using state locking
C. Using version control
D. All of the above

**Answer: D**

**Explanation:** Remote state, state locking, and version control are all essential for effective team collaboration with Terraform.

---

## Question 20

What should you do before making significant changes to production?

A. Test in a development environment
B. Review the plan carefully
C. Get approval
D. All of the above

**Answer: D**

**Explanation:** Always test changes in development, review plans carefully, and get proper approval before making significant production changes.

---

## Question 21

Which command helps debug Terraform issues?

A. `terraform debug`
B. `TF_LOG=DEBUG terraform plan`
C. `terraform verbose`
D. `terraform trace`

**Answer: B**

**Explanation:** Setting `TF_LOG=DEBUG` enables detailed logging to help debug Terraform issues.

---

## Question 22

What is the purpose of `.gitignore` in Terraform projects?

A. To ignore state files
B. To ignore sensitive files
C. To ignore provider plugins
D. All of the above

**Answer: D**

**Explanation:** `.gitignore` should exclude state files, sensitive variable files, provider plugins, and other generated files.

---

## Question 23

Which best practice helps with infrastructure documentation?

A. Adding descriptions to variables
B. Adding descriptions to outputs
C. Creating README files for modules
D. All of the above

**Answer: D**

**Explanation:** Descriptions in variables and outputs, plus README files for modules, all contribute to better documentation.

---

## Question 24

What should you do if `terraform apply` fails partway through?

A. Re-run `terraform apply`
B. Review the error and fix the issue
C. Check state for partial changes
D. All of the above

**Answer: D**

**Explanation:** If `terraform apply` fails, review the error, check state for partial changes, fix the issue, and re-run. Terraform is generally safe to re-run.

---

## Question 25

Which best practice helps ensure consistent resource naming?

A. Using variables for names
B. Using locals for computed names
C. Using consistent naming conventions
D. All of the above

**Answer: D**

**Explanation:** Variables, locals, and consistent naming conventions all help ensure consistent and maintainable resource naming.

