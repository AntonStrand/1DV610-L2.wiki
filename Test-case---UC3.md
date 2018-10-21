## Test case 3.1, Set todo to complete
Complete todo should be grayed out and the button should disappear.

### Prerequisite
 - Preform [Test case 2.3](https://github.com/AntonStrand/1DV610-L2/wiki/Test-case---UC2#test-case-23-logged-in-with-todos)

### Input:
 1. Press the `complete` button on todo `Todo 2`

### Output:
 - The `Todo 2` todo is grayed out
 - The `Todo 2` todo's `complete` button is gone
 - `Todo 1` and `Todo 3` are unaltered

---

## Test case 3.2, Completed are saved between sessions
Complete todo should be grayed out and the button should disappear.

### Prerequisite
 - Preform [Test case 3.1](#test-case-31-set-todo-to-complete)

### Input:
 1. Press the logout button
 2. Log in using the user credentials from the previous test

### Output:
 - The `Todo 2` todo is still grayed out
 - The `Todo 2` todo's `complete` button is still gone
 - `Todo 1` and `Todo 3` are unaltered