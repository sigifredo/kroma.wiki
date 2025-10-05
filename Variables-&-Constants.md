This page documents variable declaration, initialization, assignment, scoping, and errors as implemented in the current snapshot.

# TL;DR

* Declarations use `let` (mutable) or `const` (immutable).
* Uninitialized declarations default to `null`.
* Reassignment is allowed only for `let`. Reassigning a `const` throws at runtime.
* Block scope with lexical (static) resolution. Inner scopes can shadow outer names.
* Redeclaring the same name in the same block is an error.
* No hoisting: referencing a name before its declaration is an error.

# Syntax

## 1.1 Declaration

```kroma
let x;             // declared, value = null
let y = 42;        // declared, initialized
const PI = 3.14;   // constant, initialized
const empty;       // constant, value = null (cannot be reassigned)
```

## Assignment (to existing variables)

```kroma
x = 10;         // ok if x was declared with let
y = y + 1;      // ok if y is let
PI = 3.1415;    // ❌ runtime error: cannot reassign a const
z = 1;          // ❌ runtime error: "z" is not defined
```

# Initialization & Default Values

If you omit an initializer, the variable’s value is null:

```kroma
let a;     // a == null
const c;   // c == null, and cannot be reassigned later
```

Valid runtime value types today:

* `null`
* `number` (double)
* `string`
* `bool`
* `list` (literal lists exist; list operations are limited)

# Mutability Rules

* `let`: mutable - can be reassigned.
* `const`: immutable - any write after declaration throws at runtime, even if the initial value was null.

Examples:

```kroma
let counter = 0;
counter = counter + 1;  // ✅

const id = "ABC";
id = "XYZ";             // ❌ runtime error (const)

const n;                // value is null
n = 1;                  // ❌ runtime error (still a const)
```

# Scope, Shadowing & Lifetime

## Block Scope

Variables live in the smallest enclosing block `{ ... }` (or corresponding block construct). Each block creates a new environment chained to its outer environment.

```kroma
let x = 1;
{
  let x = 2;   // shadows outer x
  print x;     // prints 2
}
print x;       // prints 1
```

## Shadowing

* Declaring a name in an inner block with the same identifier as an outer block shadows the outer binding inside that inner block.
* This is allowed and behaves as expected with lexical scoping.

## Redeclaration Rules

Disallowed: redeclaring the same identifier in the same block:

```kroma
let a = 1;
let a = 2;   // ❌ error: already declared in this scope
```

Allowed: redeclaring in a nested block (this is shadowing):

```kroma
let a = 1;
{
  let a = 2; // ✅ shadows outer a
}
```

## Lifetime

A variable’s lifetime is tied to its block. Once execution leaves the block, bindings in that block are no longer accessible.

# Name Resolution & Hoisting

* Resolution is lexical: the interpreter looks for the name in the current block, then walks outward through enclosing blocks.
* No hoisting: you cannot read or assign to a variable before it is declared in the current control flow.

```kroma
print x;       // ❌ runtime error: not defined yet
let x = 10;
```

## Errors (What You’ll See)

* Use before declare / unknown identifier
  * Accessing or assigning to an identifier that doesn’t exist in the current chain of scopes triggers a runtime error (“… is not defined.”).
* Redeclare in same scope
  * Declaring an identifier that already exists in the same block triggers a runtime error.
* Reassign `const`
  * Assigning to a `const` name triggers a runtime error.

> Note: Current error messages may appear in Spanish in the console; behavior is as described above.

# Practical Examples

## Counters & Accumulation

```kroma
let sum = 0;
sum = sum + 5;    // 5
sum = sum + 7;    // 12
print sum;        // -> 12
```

## Constants for Configuration

```kroma
const TITLE = "Kroma";
print TITLE;      // "Kroma"
TITLE = "New";    // ❌ error
```

## Shadowing in Nested Blocks

```kroma
let mode = "outer";
{
  const mode = "inner-const";
  print mode;    // "inner-const"
}
print mode;      // "outer"
```

## `null` Defaults

```kroma
let a;
print a;         // null
a = 1;
print a;         // 1

const c;
print c;         // null
c = 2;           // ❌ error (const)
```

# Best Practices (Current Snapshot)

* Prefer `const` for values that must not change; use `let` for mutable state.
* Initialize variables at declaration where possible; avoid relying on implicit `null`.
* Keep scopes small: wrap temporary variables in `{ ... }` blocks to avoid name leaks.
* Avoid shadowing unless it clarifies intent; pick distinct names across nested scopes.

# Reference Summary (Implementation Notes)

* Keywords: `let`, `const`
* Default value: `null` if no initializer
* Assignment:
  * `AssignExpr` updates an existing binding through the environment chain
  * Fails on unknown names or `const` bindings
* Scoping:
  * `Environment` with `enclosing` pointer implements lexical scope
  * New blocks create a new `Environment` chained to the current one
* Errors:
  * Duplicate declaration in same scope
  * Assignment to `const`
  * Access to undefined name
