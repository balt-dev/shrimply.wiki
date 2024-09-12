There are 9 different kinds of statements:
- [Blocks](#blocks),
- [Expression Statements](#expression-statements),
- [If/Else](#ifelse),
- [Try/Recover](#tryrecover),
- [Loop, Break, and Continue](#loop),
- [Declarations](#declarations),
- and [Return](#return).

## Blocks
Blocks are notated between braces `{}`, and start a new variable scope.

Variables created within this scope will shadow other variables with the same name,
and once the block ends, variables declared within will be inaccessible.

```
{
    := y 3; /* y is 3, for now */
}
y; /* runtime error: could not find variable "y" in scope
```

## Expression Statements
[[Expressions|wiki/Expressions]] can be used as statements, followed by a semicolon.
```
+ 5 5; /* calculates 10, then discards */
```

## If/Else
Branching control flow is given through `if` statements:
```
if <predicate> <statement> [else <statement>]
```
If statements have a predicate expression, a path to take if the predicate evaluates to true, and optionally a path to take otherwise.
Chaining if statements is completely valid, as else blocks can have if statements as their body:
```
if false return 5; else if false { return 3; } else return 0;
```

## Try/Recover
Error handling is given through `try` statements:
```
try <statement> [recover <identifier> <statement>]
```
For example:
```
try / 1 0;
recover err $std::print(err);
```
If the code within the first statement crashes and the recover part of the statement exists, 
the error message will be bound to the given variable and the recover statement will be run.

## Loop
The `loop` statement starts an infinite loop:
```
loop <statement>
```
The given statement will continually run until a `break;` statement is encountered, and will immediately jump to the beginning again if a `continue;` statement is encountered.

For example:
```
:= i 1;
loop {
    $std::print(i);
    if >= i 10 break;
    = i + i 1;
}
```

## Declarations
Variables can be declared by using the `:=` operator, then an identifier, and finally an expression to assign it.
```
:= <identifier> <expression>;
```

## Return
Return statements exit from the current function with an optional value.
```
return [expression];
```
If `expression` is not supplied, the function will return `null`.