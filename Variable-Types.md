Kroma’s runtime `Value` supports five variants:

* Null
* Number (double precision)
* String (single or double quotes; escape sequences)
* Bool (`true` / `false`)
* List (`[Value, ...]`)

These are the only concrete value kinds the interpreter and standard tooling recognize in the current snapshot.

# Null

* Produced by uninitialized declarations (e.g., `let x`;, `const c`;) and by explicit `null` literals (where applicable).
* Printed form: `null`.

```kroma
let a;
print a;   // null
```

# Number

* Literal syntax uses standard digits; the scanner parses numbers as `double`.
* Printed form uses a canonical numeric representation (e.g., `1`, `3.14`).

```kroma
let n = 3.14;
print n;   // 3.14
```

# String

## Single or Double Quotes

* Both delimiters are valid: `'...'` and `"..."`.
* Supported escape sequences inside strings:
  * `\n` (newline), `\t` (tab), `\"`, `\'`, `\\`
* A newline inside a quoted string (without escape) is an error.
* Printed form preserves the content (no surrounding quotes).

```kroma
let s1 = "Hello";
let s2 = 'World';
let s3 = "Line\nBreak";
print s1;  // Hello
print s2;  // World
print s3;  // Line
           // Break
```

## Interpolated Strings (f-strings)

* Prefix with `f` and then use either quotes:
  * `f"Hello {name}"` or `f'Hello {name}'`
* Inside an f-string, expressions are written in balanced `{ ... }` braces:
  * Nested braces inside the expression are supported; braces must balance or an unbalanced-braces error is raised.
* The f-string is internally split into literal segments and embedded expressions, each expression parsed with the regular parser. At runtime the parts are evaluated and concatenated.
* Use f-strings for formatting instead of ad-hoc concatenation.

```kroma
let name = "Sigi";
let a = 5;
let b = 7;

print f"Hi {name}! {a} + {b} = {a + b}";
// Hi Sigi! 5 + 7 = 12

print f'Single quotes work too: {name}';
// Single quotes work too: Sigi
```

> Errors you may see:
> * Unbalanced braces in f-string. (e.g., missing })
> * Any parse/runtime error that occurs inside the { ... } expression.

# Bool

* Literals: `true`, `false`.
* Printed form: `true` / `false`.

```kroma
const ok = true;
print ok;   // true
```

# List

* Literal syntax: `[elem1, elem2, ...]`
* Elements can be any `Value` (including nested lists).
* Printed form shows bracketed elements, e.g., `[1, 2]`.
* Access: elements are accessed using the `[]` operator.
  * Indexing starts at 0.
  * Negative indices count from the end (`-1` is the last element, `-2` the one before, etc.).
  * Accessing an out-of-range index raises a runtime error.

```kroma
let xs = [1, 2, "kroma", true];
print xs;        // [1, 2, kroma, true]

print xs[0];     // 1
print xs[2];     // kroma

# negative indices
print xs[-1];    // true
print xs[-2];    // kroma

# nested lists
let nested = [[10, 20], [30, 40]];
print nested[0][1];   // 20
```

# Notes & Current Limits

* Strings and f-strings accept both single and double quotes.
* F-strings evaluate embedded expressions in `{ ... }` with normal expression rules.
* Lists exist as first-class values; list operations are minimal in the current snapshot (literal creation and printing are supported).
* This page intentionally avoids claiming operators or behaviors that are not guaranteed in the current build; prefer f-strings for string formatting.