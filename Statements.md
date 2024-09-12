There are 9 different kinds of statements:
- [Blocks](#blocks),
- [Expression Statements](#expression-statements),
- [If/Else](#ifelse),
- [Try/Recover](#tryrecover),
- [Loop](#loop),
- [Declarations](#declarations),
- [Break, Continue, and Return](#break-continue-and-return).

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
Branching control flow is given through `if` statements, like follows:
```
if <predicate> <statement> [else <statement>]
```
If statements have a predicate expression, a path to take if the predicate evaluates to true, and optionally a path to take otherwise.
Chaining if statements is completely valid, as else blocks can have if statements as their body:
```
if false return 5; else if false { return 3; } else return 0;
```


