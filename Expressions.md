## Table of Contents
- [Literals](#literals)
- [Identifiers](#identifiers)
- [Lists](#lists)
- [Maps](#maps)
- [Operators](#operators)
- [Function Calls](#function-calls)

## Literals
Literal values specify a set value.
There are 6 "keyword" literals:
- `null`
- `true`
- `false`
- `inf` (`number`, positive infinity)
- `-inf` (`number`, negative infinity)
- `nan` (`number`, NaN)
  5 numeric literals, specified using regex here:
- `-?\d+`, decimal `integer`
- `-?\d+\.\d*`, `number`
- `0x[A-Fa-f\d]+`, hexadecimal `integer`
- `0o[0-7]+`, octal `integer`
- `0b[01]+`, binary `integer`
  and string literals:
- `"([^"\\]|\\.)*"`

## Identifiers
Identifiers specify a path to a variable:
```
<name> [:: <name> :: <name> ...]
```

Identifiers may start with any of `[A-Za-z_]`, and successive characters may be any of `[A-Za-z0-9_]`.

If an identifier is a lone `name`, then the runtime will look in the current variable scope for a variable of that name.

If an identifier is a path of multiple `name`s, then the runtime will look for a module path with the given global variable name.

## Lists
Lists specify a list of values:
```
[<expression>, <expression>, ...]
```
This will construct a `list` variable with the result of the expressions at runtime.

## Maps
Maps specify a mapping of strings to values:
```
(<string> = <expression>, <string> = <expression>, ...)
```
Duplicate keys are allowed. In this case, all expressions with that key will be evaluated, but only the last one will be used.

## Operators
Operators specify an operation upon one or two values.

To eliminate the need for operator precedence, operators are given in [Polish Notation](https://en.wikipedia.org/wiki/Polish_notation). This means that operators come _before_ their arguments.

For example, `5 * 3 + 7` would be `+ * 5 3 7`, while `5 * (3 + 7)` would be `* 5 + 3 7`.

A table of operators is below. Any argument types with `*` after them are _strict_, and will not be coerced to. See the page on [[value coercion|wiki/Coercion]] for more details.

| Symbol               | Arguments                                | Return    | Description                                                                                                                    |
|----------------------|------------------------------------------|-----------|--------------------------------------------------------------------------------------------------------------------------------|
| `.`                  | `list` `integer`                         | `any`     | Accesses the value at the given index, `crash`ing if out of bounds.                                                            |
| `.`                  | `map` `string`                           | `any`     | Accesses the value in the given key, `crash`ing if it doesn't exist.                                                           |
| `.`                  | `string*` `integer`                      | `string`  | Retrieves the byte at the given index.                                                                                         |
| `=`                  | `any` `any`                              | `null`    | Sets an expression's target to a value - this may be an index operator, an [identifier](#identifiers), or a ternary of either. |
| `+`                  | `integer*` `integer*`                    | `integer` | Adds two integers.                                                                                                             |
| `+`                  | `number` `number`                        | `number`  | Adds two numbers.                                                                                                              |
| `+`                  | `string*` `string` or `string` `string*` | `string`  | Concatenates two strings.                                                                                                      |
| `-`                  | `integer*` `integer*`                    | `integer` | Subtracts two integers.                                                                                                        |
| `-`                  | `number` `number`                        | `number`  | Subtracts two numbers.                                                                                                         |
| `*`                  | `string*` `integer`                      | `string`  | Repeats a string a given amount of times. Empty if the number <= 0.                                                            |
| `*`                  | `integer*` `integer*`                    | `integer` | Multiplies two integers.                                                                                                       |
| `*`                  | `number` `number`                        | `number`  | Multiplies two numbers.                                                                                                        |
| `/`                  | `integer*` `integer*`                    | `integer` | Divides two integers, `crash`ing if the second is 0.                                                                           |
| `/`                  | `number` `number`                        | `number`  | Divides two numbers.                                                                                                           |
| `%`                  | `integer*` `integer*`                    | `integer` | Takes the remainder of dividing one integer by another, `crash`ing if the second is 0.                                         |
| `%`                  | `number` `number`                        | `number`  | Takes the remainder of dividing one number by another.                                                                         |
| `==`                 | `any` `any`                              | `boolean` | Checks if two values are equal. If the types are unequal, this is always `false`.                                              |
| `!=`                 | `any` `any`                              | `boolean` | Checks if two values are not equal. See above.                                                                                 |
| `<`, `<=`, `>`, `>=` | `number` `number`                        | `boolean` | Returns the ordering of two numbers, or `false` if one of them is `nan`.                                                       |
| `<`, `<=`, `>`, `>=` | `any` `any`                              | `boolean` | Returns the lexical ordering of two values.                                                                                    |
| `&`                  | `integer` `integer`                      | `integer` | Returns the bitwise AND of two integers.                                                                                       |
| `\|`                 | `integer` `integer`                      | `integer` | Returns the bitwise OR of two integers.                                                                                        |
| `<<`                 | `integer` `integer`                      | `integer` | Returns the first argument with bits shifted to the left by the second.                                                        |
| `>>`                 | `integer` `integer`                      | `integer` | Returns the first argument with bits shifted to the right by the second.                                                       |
| `^`                  | `boolean*` `boolean*`                    | `boolean` | Checks if the two booleans are unequal - this is equivalent to a logical XOR.                                                  |
| `^`                  | `integer` `integer`                      | `integer` | Returns the bitwise XOR of the two integers.                                                                                   |
| `&&`                 | `boolean` `boolean`                      | `boolean` | Takes the logical AND of two booleans, short-circuiting if the first is false.                                                 |
| `\|\|`               | `boolean` `boolean`                      | `boolean` | Takes the logical OR of two booleans, short-circuiting if the first is true.                                                   |
| `?`                  | `boolean` `any` `any`                    | `any`     | Evaluates and returns the second argument if the first is true, or the third otherwise.                                        |

## Function Calls
Function calls call a function with a given amount of arguments and return its value.
```
$ <path> (<expression>, <expression>, ...)
```