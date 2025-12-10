# Q&A: Advanced Topics

## Question 1

Which meta-argument creates multiple resource instances from a list or map?

A. `count`
B. `for_each`
C. Both A and B
D. `multiple`

**Answer: C**

**Explanation:** Both `count` and `for_each` can create multiple instances. `count` uses a number, `for_each` uses a map or set.

---

## Question 2

What is the difference between `count` and `for_each`?

A. `count` uses numbers, `for_each` uses maps/sets
B. `for_each` is more flexible and preserves resource identity
C. `count` creates resources with indices, `for_each` uses keys
D. All of the above

**Answer: D**

**Explanation:** `count` creates resources with numeric indices (e.g., `[0]`, `[1]`), while `for_each` uses map keys or set values, providing better resource identity and flexibility.

---

## Question 3

Which lifecycle rule creates a new resource before destroying the old one?

A. `create_before_destroy = true`
B. `replace_before_destroy = true`
C. `new_before_old = true`
D. `swap_before_destroy = true`

**Answer: A**

**Explanation:** `create_before_destroy = true` ensures Terraform creates a replacement resource before destroying the old one, useful for resources that can't be replaced in-place.

---

## Question 4

What does `ignore_changes` in a lifecycle block do?

A. Ignores all changes to the resource
B. Ignores changes to specified attributes
C. Prevents resource updates
D. Skips validation

**Answer: B**

**Explanation:** `ignore_changes` tells Terraform to ignore changes to specific attributes, useful when external processes modify resources.

---

## Question 5

Which function transforms a list using a for expression?

A. `map()`
B. `transform()`
C. `for_each()`
D. `[for ... in ... : ...]`

**Answer: D**

**Explanation:** For expressions use the syntax `[for item in list : expression]` to transform lists, maps, and sets.

---

## Question 6

What is a dynamic block used for?

A. To create resources dynamically
B. To create nested blocks dynamically
C. To create variables dynamically
D. To create outputs dynamically

**Answer: B**

**Explanation:** Dynamic blocks generate multiple nested blocks based on a collection, useful for security group rules, tags, etc.

---

## Question 7

Which splat expression gets all IDs from a resource with count?

A. `aws_instance.web[*].id`
B. `aws_instance.web[].id`
C. `aws_instance.web.all.id`
D. `aws_instance.web.*.id`

**Answer: A**

**Explanation:** The splat expression `[*]` accesses attributes from all instances created with `count` or `for_each`.

---

## Question 8

What is the purpose of `locals`?

A. To define local variables
B. To store computed values
C. To avoid repetition
D. All of the above

**Answer: D**

**Explanation:** `locals` blocks define local values that can be computed and reused throughout the configuration, reducing repetition.

---

## Question 9

Which function checks if a list contains a value?

A. `contains(list, value)`
B. `has(list, value)`
C. `includes(list, value)`
D. `in(list, value)`

**Answer: A**

**Explanation:** The `contains()` function returns true if a list contains the specified value.

---

## Question 10

What does `terraform console` do?

A. Opens a web console
B. Provides an interactive console for testing expressions
C. Shows console output
D. Connects to Terraform Cloud

**Answer: B**

**Explanation:** `terraform console` provides an interactive command-line console for evaluating and experimenting with Terraform expressions.

---

## Question 11

Which function reads a file and returns its contents?

A. `readfile()`
B. `file()`
C. `loadfile()`
D. `getfile()`

**Answer: B**

**Explanation:** The `file()` function reads the contents of a file at the given path and returns them as a string.

---

## Question 12

What is the purpose of `templatefile()`?

A. To read template files
B. To render template files with variables
C. To create template files
D. To validate template files

**Answer: B**

**Explanation:** `templatefile(path, vars)` reads a file at the given path and renders it as a template using the supplied variable values.

---

## Question 13

Which function converts a value to a string?

A. `string()`
B. `tostring()`
C. `str()`
D. `toString()`

**Answer: B**

**Explanation:** The `tostring()` function converts a value to a string representation.

---

## Question 14

What does `merge()` do?

A. Combines multiple maps into one
B. Combines multiple lists into one
C. Merges state files
D. Combines workspaces

**Answer: A**

**Explanation:** The `merge()` function takes an arbitrary number of maps and returns a single map containing all key-value pairs.

---

## Question 15

Which function gets the current timestamp?

A. `now()`
B. `timestamp()`
C. `time()`
D. `current_time()`

**Answer: B**

**Explanation:** The `timestamp()` function returns the current date and time in UTC as a string in RFC 3339 format.

---

## Question 16

What is the purpose of `depends_on`?

A. To create explicit dependencies
B. To define resource order
C. To ensure resources are created in sequence
D. All of the above

**Answer: D**

**Explanation:** `depends_on` creates explicit dependencies when Terraform cannot automatically detect them through resource references.

---

## Question 17

Which function calculates a subnet CIDR?

A. `cidrsubnet()`
B. `subnet()`
C. `calculate_subnet()`
D. `get_subnet()`

**Answer: A**

**Explanation:** `cidrsubnet(prefix, newbits, netnum)` calculates a subnet address within a given IP network address prefix.

---

## Question 18

What does `lookup()` do?

A. Looks up a value in a map
B. Searches for a resource
C. Finds a file
D. Queries a data source

**Answer: A**

**Explanation:** `lookup(map, key, default)` retrieves a value from a map given its key, with an optional default value if the key doesn't exist.

---

## Question 19

Which function gets the keys of a map?

A. `keys()`
B. `map_keys()`
C. `get_keys()`
D. `key_list()`

**Answer: A**

**Explanation:** The `keys()` function returns a list of all keys in the given map.

---

## Question 20

What is the purpose of `element()`?

A. To get an element from a list
B. To add an element to a list
C. To remove an element from a list
D. To find an element in a list

**Answer: A**

**Explanation:** `element(list, index)` retrieves a single element from a list by index, wrapping around if the index is greater than the list length.

---

## Question 21

Which function splits a string into a list?

A. `split()`
B. `divide()`
C. `separate()`
D. `break()`

**Answer: A**

**Explanation:** `split(separator, string)` divides a string into a list by a given separator.

---

## Question 22

What does `join()` do?

A. Joins two strings
B. Joins a list into a string
C. Joins two lists
D. Joins maps

**Answer: B**

**Explanation:** `join(separator, list)` concatenates all elements of a list into a single string, separated by the given separator.

---

## Question 23

Which function gets the length of a collection?

A. `size()`
B. `length()`
C. `count()`
D. `len()`

**Answer: B**

**Explanation:** The `length()` function returns the number of elements in a given list, map, or string.

---

## Question 24

What is the purpose of `format()`?

A. To format numbers
B. To format strings using format specifiers
C. To format dates
D. To format state files

**Answer: B**

**Explanation:** `format(spec, values...)` produces a string by formatting a number of values according to a format string, similar to printf.

---

## Question 25

Which function converts a string to a number?

A. `number()`
B. `tonumber()`
C. `parse_number()`
D. `to_int()`

**Answer: B**

**Explanation:** The `tonumber()` function converts a string to a number, returning an error if the string is not a valid number.

