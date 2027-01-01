# NCL
NCL (Nzzhxl Coding Language), is a custom made programming language that uses conventional text-based syntax.
NCL & NBL (Nzzhxl Binary Language) Are Two Syntactic Forms of the Same Programming Language.

## Language Syntax:
- Text-Based Syntax.
- Case-Sensitive Syntax & Identifiers.
- Statements Can Be Separated by Lines or Semicolons.
- Supports Custom Category & Function Configurations.
- Supports Implicit & Explicit Variable Declarations.
- Supports Arithmetic Expressions, Comparison & Logical Operators, Variables & Strings.
- Supports Conditional Statements, Loops & User-Defined Functions.
- Supports Single-Line & Multi-Line Comments.

### CLI Commands:
- `-ncl` - Run a .ncl File.
- `-create` - Create a .ncl File.
- `--convert` - Convert a .ncl File Into a .nbl File.
- `--about` - Information About NCL.
- `--debug` - Display Debug Information.
- `--no-template` - Create an Empty .ncl File.
- `--alt-template` - Create a .ncl File With a Smaller Template.
- `--overwrite` - Overwrite an Existing File.

### Functions (Simplified):
- var - Create a Variable.
- set - Assign a Value to an Existing Variable.
- print - Print Values or Evaluate & Print Expressions.
- Function Call - Call a Function.
- if, else if, else - Execute Statements Based on a Condition.
- while, for, do - Repeatedly Execute Statements.
- function - Create a Function.
- return - Return a Value From a Function.
- input - Receive User Input.
- break - Exit a Loop.
- continue - Skip to the Next Iteration of a Loop.

### Functions (Extended):
- var - Explicitly Create a Variable.
**Example:** `var A = 5`
- set - Explicitly Assign a New Value to an Existing Variable.
**Example:** `set A = 3`
- print - Print Strings, Variables or Expressions.
**Example:** `print 5 + 3`
- Function Call - Call a User-Defined Function With or Without Arguments.
**Example:** `F()`
- if, else if, else - Execute Statements Based on Conditions.
**Example:** `if A > 0 { print A }`
- while, for, do - Execute Statements Using While, For, Do-While & C-Style For Loops.
**Example:** `while A < 5 { A = A + 1 }`
- function - Create a Function With or Without Parameters.
**Example:** `function F() { print 5 }`
- return - Exit a Function With or Without a Return Value.
**Example:** `return 5`
- input - Receive User Input With or Without a Prompt.
**Example:** `input()`
- break - Exit the Current Loop.
**Example:** `break`
- continue - Skip to the Next Iteration of the Current Loop.
**Example:** `continue`

### Variable Declaration & Assignment:
Variables Can Be Declared & Assigned Without Explicitly Using `var` or `set`.
**Example:** `A = 5`

### Example Program:
```plaintext
A = 5
print A
A = 3
print A
```

**Output:**
```plaintext
5
3
```

### NBL Conversion:
Use `--convert` to Convert Text-Based NCL Source Code Into Binary-Based NBL Source Code Without Executing It.

**Example:** `ncl -ncl example.ncl --convert`
**Output File:** `example.nbl`

### Execution:
The Current Implementation Uses an Embedded NBL Interpreter to Execute Programs. A Separate Installation of NBL Is Not Required.
