# Ranges

Use a **range expression** to produce a sequence of numbers. Ranges are **inclusive** on the end bound.

## Syntax

```kroma
start .. end
start .. end by step
```
* `start`: number (integer or floating-point)
* `end`: number (inclusive).
* `step`: optional number (can be integer or floating-point)
  * If omitted, the default is `1`.

## Quick examples

```kroma
1..4                 // [1, 2, 3, 4]
1..7 by 2            // [1, 3, 5, 7]
7..1 by -2           // [7, 5, 3, 1]
1..4 by 0.5          // [1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0]
7..1 by -1.5         // [7.0, 5.5, 4.0, 2.5, 1.0]
5..5                 // [5]
```

> Note: Descending ranges require a negative `step`. The behavior of `start > end` without an explicit negative step is not guaranteed.

## What it returns

A list of numbers that you can iterate or pass to functions.

```kroma
let xs = 1..4         // xs is [1, 2, 3, 4]
print(xs)             // prints the list
```

## Looping over a range

```kroma
for i in 1..4 {
  print(i)
}

// prints: 1 2 3 4
```

With a custom step:

```kroma
for x in 1..4 by 0.5 {
  draw(x)
}
```

Descending:

```kroma
for i in 7..1 by -2 {
  print(i)
}
// prints: 7 5 3 1
```

## Rules & edge cases

* Inclusive end: `start .. end` includes `end` if it aligns with the stepping.
* Default step: `1` when step is omitted.
* Numbers: Integers and floats are supported. Large integers up to `2^53 − 1` are preserved exactly.
* Zero step: `by 0` is not valid at runtime. The interpreter will error.
* Floating-point steps: Termination is based on step accumulation; minor rounding may occur. Prefer steps like `0.5` over long repeating decimals.

## Examples reference
| Expression   | Result |
|--------------|--------|
| `1..4`         | `[1, 2, 3, 4]` |
| `1..7 by 2`    | `[1, 3, 5, 7]` |
| `7..1 by -2`   | `[7, 5, 3, 1]` |
| `1..4 by 0.5`  | `[1.0, 1.5, 2.0, 2.5, 3.0, 3.5, 4.0]` |
| `7..1 by -1.5` | `[7.0, 5.5, 4.0, 2.5, 1.0]` |
| `5..5`         | `[5]` |

## Common pitfalls

* Use a negative step for descending ranges (e.g., `10..1 by -1`), not `10..1` alone.
* Avoid `by 0` - it raises a runtime error.
* With floating steps, tiny rounding differences are normal; if you’re comparing floats, use tolerances instead of strict equality.