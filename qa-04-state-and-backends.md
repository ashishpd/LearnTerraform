# Q&A: State and Backends

## Question 1

What is the primary purpose of Terraform state?

A. To store variable values
B. To map configuration to real-world resources
C. To cache provider plugins
D. To store module source code

**Answer: B**

**Explanation:** Terraform state maps your configuration to real-world resources, tracking which resources exist, their attributes, and dependencies.

---

## Question 2

Where is the Terraform state file stored by default?

A. `~/.terraform/state`
B. `terraform.tfstate` in the current directory
C. Remote backend only
D. `state/terraform.tfstate`

**Answer: B**

**Explanation:** By default, Terraform stores state locally in `terraform.tfstate` in the current working directory.

---

## Question 3

Which backend type is used for AWS?

A. `aws`
B. `s3`
C. `aws-s3`
D. `amazon`

**Answer: B**

**Explanation:** The S3 backend stores state in an AWS S3 bucket, often with DynamoDB for state locking.

---

## Question 4

What is the purpose of state locking?

A. To encrypt state files
B. To prevent concurrent modifications
C. To version state files
D. To backup state files

**Answer: B**

**Explanation:** State locking prevents multiple Terraform operations from running simultaneously, which could corrupt the state file.

---

## Question 5

Which DynamoDB table attribute is used for state locking?

A. `StateID`
B. `LockID`
C. `TerraformLock`
D. `LockKey`

**Answer: B**

**Explanation:** DynamoDB tables for state locking must have a hash key named `LockID` of type string.

---

## Question 6

What command migrates state to a new backend?

A. `terraform migrate`
B. `terraform init -migrate-state`
C. `terraform state migrate`
D. `terraform backend migrate`

**Answer: B**

**Explanation:** When you change backend configuration, run `terraform init -migrate-state` to migrate the state to the new backend.

---

## Question 7

Which command lists all resources in state?

A. `terraform state list`
B. `terraform list state`
C. `terraform show state`
D. `terraform state show`

**Answer: A**

**Explanation:** `terraform state list` displays all resources currently tracked in the state.

---

## Question 8

What command shows details of a specific resource in state?

A. `terraform state show <resource>`
B. `terraform show <resource>`
C. `terraform state display <resource>`
D. `terraform display <resource>`

**Answer: A**

**Explanation:** `terraform state show <resource>` displays detailed information about a specific resource in the state.

---

## Question 9

Which command imports an existing resource into state?

A. `terraform import <resource_type>.<name> <resource_id>`
B. `terraform state import <resource_type>.<name> <resource_id>`
C. `terraform add <resource_type>.<name> <resource_id>`
D. `terraform include <resource_type>.<name> <resource_id>`

**Answer: A**

**Explanation:** `terraform import` brings existing infrastructure under Terraform management by adding it to state.

---

## Question 10

What happens if state locking fails?

A. Terraform continues anyway
B. Terraform waits for the lock
C. Terraform creates a new state file
D. Terraform deletes the lock

**Answer: B**

**Explanation:** If state locking fails (lock already exists), Terraform waits for the lock to be released before proceeding.

---

## Question 11

Which command removes a resource from state without destroying it?

A. `terraform state remove <resource>`
B. `terraform state rm <resource>`
C. `terraform remove <resource>`
D. `terraform delete <resource>`

**Answer: B**

**Explanation:** `terraform state rm <resource>` removes a resource from state without destroying the actual resource.

---

## Question 12

What is the purpose of `terraform state mv`?

A. To move resources between workspaces
B. To rename resources in state
C. To backup state files
D. To delete resources

**Answer: B**

**Explanation:** `terraform state mv` moves or renames resources within the state file, useful when refactoring configuration.

---

## Question 13

Which backend configuration enables encryption at rest?

A. `encrypt = true`
B. `encryption = true`
C. `encrypted = true`
D. `secure = true`

**Answer: A**

**Explanation:** The `encrypt = true` argument in backend configuration enables encryption of state files at rest.

---

## Question 14

What command refreshes state with real-world resource values?

A. `terraform refresh`
B. `terraform state refresh`
C. `terraform update state`
D. `terraform sync state`

**Answer: A**

**Explanation:** `terraform refresh` updates the state file with the current real-world state of resources.

---

## Question 15

Which backend is used for Terraform Cloud?

A. `terraform-cloud`
B. `cloud`
C. `remote`
D. `tfe`

**Answer: B**

**Explanation:** Terraform Cloud uses the `cloud` backend block (or the older `remote` backend).

---

## Question 16

What happens to state when using workspaces with a remote backend?

A. All workspaces share one state file
B. Each workspace has a separate state file
C. State is not used with workspaces
D. Only the default workspace has state

**Answer: B**

**Explanation:** With workspaces, each workspace maintains its own state file, stored with the workspace name in the path (e.g., `env:/dev/terraform.tfstate`).

---

## Question 17

Which command downloads the current state file?

A. `terraform state download`
B. `terraform state pull`
C. `terraform state get`
D. `terraform state fetch`

**Answer: B**

**Explanation:** `terraform state pull` downloads the current state and outputs it to stdout, useful for inspection or backup.

---

## Question 18

What is the purpose of `terraform force-unlock`?

A. To unlock state for editing
B. To remove a stuck lock
C. To disable locking
D. To backup state

**Answer: B**

**Explanation:** `terraform force-unlock <LOCK_ID>` removes a stuck state lock. Use with caution and only when certain no other operation is running.

---

## Question 19

Which Azure backend stores Terraform state?

A. `azure`
B. `azurerm`
C. `azure-storage`
D. `azure-blob`

**Answer: B**

**Explanation:** The `azurerm` backend stores state in Azure Storage accounts using blob storage.

---

## Question 20

What should you never commit to version control?

A. `.tf` files
B. `.tfvars` files
C. `.tfstate` files
D. `variables.tf` files

**Answer: C**

**Explanation:** State files (`.tfstate`) should never be committed to version control as they may contain sensitive information and can cause conflicts.

---

## Question 21

Which GCS backend stores Terraform state?

A. `gcs`
B. `google`
C. `gcp`
D. `google-cloud`

**Answer: A**

**Explanation:** The `gcs` backend stores state in Google Cloud Storage buckets.

---

## Question 22

What is the state file format?

A. YAML
B. JSON
C. HCL
D. TOML

**Answer: B**

**Explanation:** Terraform state files are stored in JSON format, though they should not be edited manually.

---

## Question 23

Which command shows the current state in human-readable format?

A. `terraform state show`
B. `terraform show`
C. `terraform state display`
D. `terraform display`

**Answer: B**

**Explanation:** `terraform show` displays the current state in a human-readable format.

---

## Question 24

What is the purpose of state file versioning?

A. To track changes
B. To enable rollback
C. To prevent corruption
D. All of the above

**Answer: D**

**Explanation:** State file versioning (enabled on S3, Azure Storage, GCS) allows you to track changes, rollback to previous versions, and recover from corruption.

---

## Question 25

Which backend configuration option is required for S3 state locking?

A. `lock_table`
B. `dynamodb_table`
C. `locking_table`
D. `state_lock_table`

**Answer: B**

**Explanation:** The `dynamodb_table` argument in the S3 backend configuration enables state locking using a DynamoDB table.

