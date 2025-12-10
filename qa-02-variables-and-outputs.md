# Q&A: Variables and Outputs

## Question 1

Which of the following is a valid variable type in Terraform?

A. `string`
B. `number`
C. `bool`
D. All of the above

**Answer: D**

**Explanation:** Terraform supports multiple primitive types including string, number, bool, as well as complex types like list, map, object, tuple, set, and any.

---

## Question 2

How do you reference a variable in Terraform configuration?

A. `variable.instance_type`
B. `var.instance_type`
C. `vars.instance_type`
D. `$instance_type`

**Answer: B**

**Explanation:** Variables are referenced using the `var.variable_name` syntax.

---

## Question 3

Which method has the highest precedence for variable assignment?

A. Default values
B. `terraform.tfvars` files
C. Environment variables (`TF_VAR_*`)
D. Command-line flags (`-var`)

**Answer: C**

**Explanation:** Environment variables (`TF_VAR_*`) have the highest precedence, followed by `-var` and `-var-file` flags, then `.tfvars` files, and finally default values.

---

## Question 4

What is the purpose of the `sensitive` argument in a variable block?

A. To encrypt the variable value
B. To prevent the value from being displayed in logs
C. To require the variable
D. To validate the variable

**Answer: B**

**Explanation:** The `sensitive = true` argument prevents variable values from being displayed in logs or plan output, but doesn't encrypt them.

---

## Question 5

Which file is automatically loaded by Terraform if present?

A. `variables.tf`
B. `terraform.tfvars`
C. `terraform.vars`
D. `vars.tf`

**Answer: B**

**Explanation:** Terraform automatically loads `terraform.tfvars` and `terraform.tfvars.json` files if present in the current directory.

---

## Question 6

What is the correct syntax for a list variable?

A. `variable "zones" { type = list }`
B. `variable "zones" { type = list(string) }`
C. `variable "zones" { type = array }`
D. `variable "zones" { type = []string }`

**Answer: B**

**Explanation:** List variables must specify the element type: `type = list(string)`, `type = list(number)`, etc.

---

## Question 7

Which validation block ensures a variable meets certain conditions?

A. `check`
B. `validate`
C. `condition`
D. `rule`

**Answer: B**

**Explanation:** The `validation` block within a variable declaration ensures the variable value meets specified conditions.

---

## Question 8

What is the purpose of an output in Terraform?

A. To store variable values
B. To expose values from a configuration
C. To import resources
D. To validate configuration

**Answer: B**

**Explanation:** Outputs expose values from your Terraform configuration that can be displayed or used by other configurations.

---

## Question 9

Which command displays all outputs?

A. `terraform output`
B. `terraform show-outputs`
C. `terraform list-outputs`
D. `terraform outputs`

**Answer: A**

**Explanation:** `terraform output` displays all outputs, or a specific output if a name is provided.

---

## Question 10

How do you mark an output as sensitive?

A. `sensitive = true`
B. `encrypt = true`
C. `hidden = true`
D. `private = true`

**Answer: A**

**Explanation:** The `sensitive = true` argument in an output block prevents the value from being displayed in logs.

---

## Question 11

Which of the following is a valid way to set a variable via command line?

A. `terraform apply -var instance_type=t3.large`
B. `terraform apply -var="instance_type=t3.large"`
C. `terraform apply --variable instance_type=t3.large`
D. Both A and B

**Answer: B**

**Explanation:** The `-var` flag requires the format `-var="key=value"` with quotes and equals sign.

---

## Question 12

What is the correct syntax for a map variable?

A. `variable "tags" { type = map }`
B. `variable "tags" { type = map(string) }`
C. `variable "tags" { type = object }`
D. `variable "tags" { type = dict }`

**Answer: B**

**Explanation:** Map variables must specify the value type: `type = map(string)`, `type = map(number)`, etc.

---

## Question 13

Which environment variable sets a Terraform variable named `region`?

A. `TF_REGION`
B. `TF_VAR_region`
C. `TERRAFORM_REGION`
D. `VAR_region`

**Answer: B**

**Explanation:** Environment variables for Terraform variables use the prefix `TF_VAR_` followed by the variable name.

---

## Question 14

What happens if a required variable has no default value and is not provided?

A. Terraform uses a random value
B. Terraform prompts for the value
C. Terraform fails with an error
D. Terraform uses `null`

**Answer: C**

**Explanation:** If a variable has no default value and is not provided, Terraform will fail with an error asking for the variable value.

---

## Question 15

Which of the following is a valid object variable type?

A. `type = object({ name = string, age = number })`
B. `type = object { name string, age number }`
C. `type = object(name: string, age: number)`
D. `type = object["name" => string, "age" => number]`

**Answer: A**

**Explanation:** Object types specify attribute names and their types: `type = object({ attribute = type })`

---

## Question 16

How do you reference a module output?

A. `module.module_name.output_name`
B. `output.module_name.output_name`
C. `var.module_name.output_name`
D. `module_name.output_name`

**Answer: A**

**Explanation:** Module outputs are referenced using `module.module_name.output_name`.

---

## Question 17

Which argument is required in an output block?

A. `description`
B. `value`
C. `sensitive`
D. `depends_on`

**Answer: B**

**Explanation:** The `value` argument is required in every output block to specify what value to output.

---

## Question 18

What is the purpose of the `description` argument in variables and outputs?

A. To validate the value
B. To document what the variable/output is for
C. To set a default value
D. To encrypt the value

**Answer: B**

**Explanation:** The `description` argument provides documentation for variables and outputs, displayed in help text.

---

## Question 19

Which command displays outputs as JSON?

A. `terraform output -json`
B. `terraform output --json`
C. `terraform output json`
D. `terraform json-output`

**Answer: A**

**Explanation:** The `-json` flag formats outputs as JSON: `terraform output -json`.

---

## Question 20

What is the correct syntax for a tuple variable?

A. `type = tuple([string, number])`
B. `type = tuple(string, number)`
C. `type = tuple{string, number}`
D. `type = [string, number]`

**Answer: A**

**Explanation:** Tuple types specify a sequence of types: `type = tuple([type1, type2, ...])`

---

## Question 21

Which file extension is used for variable definition files?

A. `.tf`
B. `.tfvars`
C. `.vars`
D. `.variables`

**Answer: B**

**Explanation:** Variable definition files use the `.tfvars` extension (e.g., `terraform.tfvars`, `production.tfvars`).

---

## Question 22

What is the `any` type used for?

A. To accept any value type
B. To accept only strings
C. To accept only numbers
D. To accept only booleans

**Answer: A**

**Explanation:** The `any` type allows a variable to accept any value type, useful for flexible configurations.

---

## Question 23

How do you set multiple variables from a file?

A. `terraform apply -var-file=production.tfvars`
B. `terraform apply --vars-file=production.tfvars`
C. `terraform apply -vars=production.tfvars`
D. `terraform apply -file=production.tfvars`

**Answer: A**

**Explanation:** The `-var-file` flag loads variable values from a file: `terraform apply -var-file=production.tfvars`.

---

## Question 24

Which validation condition checks if a value is in a list?

A. `contains(list, value)`
B. `in(list, value)`
C. `has(list, value)`
D. `includes(list, value)`

**Answer: A**

**Explanation:** The `contains()` function checks if a list contains a value: `contains(["a", "b"], "a")` returns `true`.

---

## Question 25

What is the purpose of `depends_on` in an output block?

A. To specify output dependencies
B. To create explicit dependencies for the output
C. To delay output generation
D. To validate output values

**Answer: B**

**Explanation:** `depends_on` in an output block creates explicit dependencies, ensuring resources are created before the output is computed.

