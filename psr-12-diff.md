# Differences between Stefna Codestyle and PSR-12

This document outlines the differences between the code-style enforced by this repository and the [PSR-12](https://www.php-fig.org/psr/psr-12/) standard.

## Summary

The Stefna Codestyle is based on PSR-12 but introduces several key changes to better suit our development preferences. The most notable differences are the use of **tabs** for indentation and the requirement that control structure keywords like `else` and `catch` must start on a **new line**.

## Detailed Differences

### 1. Indentation
- **PSR-12**: MUST use 4 spaces for indentation.
- **Stefna**: MUST use **tabs** for indentation.

### 2. Control Structures
- **Placement of `else`, `elseif`, `catch`, `finally`**:
    - **PSR-12**: MUST be on the same line as the closing brace of the previous block.
    - **Stefna**: MUST be on a **new line**.
- **Indentation of multi-line `if` statements**:
    - **Stefna**: Allows multi-line `if` statements to be indented less if the first condition starts on the same line as the opening parenthesis.
- **Closing Braces**:
    - **Stefna**: The closing brace of a control structure MUST be on its own line, except for empty bodies which can be on a single line (e.g., `if (false) {}`).
- **Empty Catch/Finally**:
    - **Stefna**: A `catch` block cannot have an exception variable if it is empty.
    - **Stefna**: A `finally` block MUST NOT be empty.

### 3. Functions and Methods
- **Opening Braces**:
    - **PSR-12**: For multi-line function declarations, the opening brace MUST be on its own line.
    - **Stefna**: The opening brace SHOULD be on the **same line** as the declaration, even for multi-line declarations.
- **Empty Bodies**:
    - **Stefna**: Allows empty methods or functions on a single line (e.g., `public function empty(): void {}`).
- **Naming**:
    - **PSR-12**: Method names MUST be in `camelCase`.
    - **Stefna**: Allows method names to be in `ALL_UPPER_CASE` in addition to `camelCase`.
- **Parameter Placement**:
    - **Stefna**: In multi-line declarations, the first parameter MUST NOT be on the same line as the opening parenthesis.
- **Internal Spacing**:
    - **Stefna**: The first line after the opening brace `{` MUST NOT be empty.
    - **Stefna**: Spacing between statements inside a function MUST be either 0 or 1 blank line.
- **Static Closures**:
    - **Stefna**: Closures MUST be declared as `static` if they do not use `$this`.

### 4. File Header and Declare Statement
- **Strict Types**:
    - **PSR-12**: The `declare(strict_types=1);` statement MUST be on the first line after the opening tag.
    - **Stefna**: Enforces that `<?php declare(strict_types=1);` is the **first line** in the file, with exactly one space between the tag and the statement.

### 5. Doc Comments
- **Single-line Doc Blocks**:
    - **Stefna**: Allows several tags to be used in a single-line doc block, including `@var`, `@phpstan-var`, `@type`, `@lang`, `@noinspection`, `@use`, `@deprecated`, and `@phpstan-ignore-next-line`.
- **Return Tag**:
    - **Stefna**: The `@return` tag does not require a description.

### 6. Arrays
- **Syntax**:
    - **Stefna**: Enforces the short array syntax `[]` and disallows the long `array()` syntax.
- **Trailing Comma**:
    - **Stefna**: Enforces trailing commas in all multi-line arrays.

### 7. Miscellaneous
- **Strings**:
    - **Stefna**: Enforces the use of single quotes for strings that do not contain variables.
- **Class Member Spacing**:
    - **Stefna**: Enforces specific spacing between class members and methods using Slevomat rules.

### 8. Additional Rules (Slevomat)
Stefna includes several rules from the Slevomat Coding Standard:
- **Unused Uses**: Enforces removal of unused `use` statements.
- **Alphabetical Uses**: Enforces alphabetically sorted `use` statements.
- **Disallow Group Use**: Disallows grouping `use` statements (e.g., `use Foo\{Bar, Baz};`).
- **Yoda Comparisons**: Disallows Yoda-style comparisons (e.g., `if (null === $var)`).
- **Trailing Comma in Declarations/Calls**: Enforces trailing commas in multi-line function declarations and calls.
