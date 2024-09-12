## Null

Null is a type with only one valid value, `null`. It's usually seen as the type of arguments not passed into a function.

### Coercion
| Source Type | Coercion      |
|-------------|---------------|
| `null`      | Unchanged     | 
| `boolean`   | Cannot coerce |
| `integer`   | Cannot coerce |
| `number`    | Cannot coerce |
| `string`    | Cannot coerce |
| `list`      | Cannot coerce |
| `map`       | Cannot coerce |
| `extern`    | Cannot coerce |

## Boolean

Booleans have two values, `true` and `false`.

### Coercion
| Source Type | Coercion   |
|-------------|------------|
| `null`      | `false`    | 
| `boolean`   | Unchanged  |
| `integer`   | N > 0      |
| `number`    | N > 0.     |
| `string`    | Length > 0 |
| `list`      | Length > 0 |
| `map`       | Length > 0 |
| `extern`    | `false`    |


## Integer

Integers, stored internally as a `int64_t`, hold integral numeric values.

### Coercion
| Source Type | Coercion            |
|-------------|---------------------|
| `null`      | Cannot coerce       | 
| `boolean`   | 1 if `true`, else 0 |
| `integer`   | Unchanged           |
| `number`    | Truncate to integer |
| `string`    | Cannot coerce       |
| `list`      | Cannot coerce       |
| `map`       | Cannot coerce       |
| `extern`    | Cannot coerce       |


## Number

Numbers, stored internally as a `double`, hold real numeric values.

### Coercion
| Source Type | Coercion                         |
|-------------|----------------------------------|
| `null`      | Cannot coerce                    | 
| `boolean`   | 1.0 if `true`, else 0.0          |
| `integer`   | Add decimals, may lose precision |
| `number`    | Unchanged                        |
| `string`    | Cannot coerce                    |
| `list`      | Cannot coerce                    |
| `map`       | Cannot coerce                    |
| `extern`    | Cannot coerce                    |

## String

Strings store an immutable collection of nonzero bytes.

### Coercion

| Source Type | Coercion                                |
|-------------|-----------------------------------------|
| `null`      | `"null"`                                | 
| `boolean`   | "true" if `true`, else "false"          |
| `integer`   | Lexicographic representation of integer |
| `number`    | Lexicographic representation of number  |
| `string`    | Unchanged                               |
| `list`      | `[value, value, ...]` *                 |
| `map`       | `("key" = value, "key" = value, ...)` * |
| `extern`    | `"<extern (ADDRESS)>"`                  |

_* If a list or map contains itself, it will be represented with `...`_

## List

Lists store a collection of values, and are copied shallow.

Lists are only considered equal if they're referencing the same collection under the hood.

**Important:** Letting a list that references itself, even indirectly, go out of scope will cause a memory leak.

For example, in this program:

```
:= a [1, 2, 3];
:= b [1, 2, 3];
```

`a` is not considered to be `==` to `b`, as they are distinct lists.


### Coercion

| Source Type | Coercion      |
|-------------|---------------|
| `list`      | Unchanged     |
| `any`       | Cannot coerce |

## Map

Maps store a mapping of strings to values, and are copied shallow, like lists.

Maps follow the same equality rules as lists.

**Important:** Letting a map that references itself, even indirectly, go out of scope will cause a memory leak.

### Coercion

| Source Type | Coercion      |
|-------------|---------------|
| `map`       | Unchanged     |
| `any`       | Cannot coerce |


## Extern

Values with type `extern` represent external data given to you by a foreign library (i.e. `std`).

This value type currently goes unused.

### Coercion

| Source Type | Coercion      |
|-------------|---------------|
| `extern`    | Unchanged     |
| `any`       | Cannot coerce |