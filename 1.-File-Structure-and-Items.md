Each program file has the extension `.spl`, short for "shrimple programming language".

These programs can have 3 kinds of top-level items:
- module imports e.g. `use module;` or `use parent::child;`
- functions e.g. `fn main(args) {}`
- global declarations e.g. `:= x 5;`

Files always implicitly have [[The Standard Library]] imported under the module `std`.

## Module imports

Module imports are resolved as follows:
1. Search the program's parent directory, then all folders in the `SHRIMPLY_MOD_PATHS` environment variable (e.g. `/shrimply/mod;/home/baltdev/.local/shrimply/mod;`), for folders with the top level name of the import
2. For every item until the last, find a folder with the corresponding name
3. On the last item, find a file with the extension `.spl`, and import that as a module

For example, say we have a `use parent::child::grandchild;`.

The interpreter would search like this:
1. Search current directory for folders called `parent`
2. Search that directory for a folder called `child`
3. Search that directory for files called `grandchild.spl`
4. Items in `grandchild.spl` are accessible under the namespace `grandchild`

Another example:

Say we have a `use foreign::util;`, where `foreign` isn't in the current directory, but another directory in `SHRIMPLY_MOD_PATHS="/shrimply/mod;"`.

The interpreter would search like this:
1. Search current directory for folders called `foreign` - not found!
2. Check if a directory called `/shrimply/mod/foreign`
3. Search that directory for a file called `util.spl`
4. Items in `util.spl` are accessible under the namespace `util`

Note that having a file and folder called the same thing is perfectly fine!

What's not fine is a dependency cycle - i.e, having two files depend on each other. The runtime will detect this and raise an error.

## Functions

Functions are notated with the `fn` keyword, then an identifier, then a list of arguments, and finally, a statement.

For example:
```
fn example(one, two, three) { return one; }
```
This defines a function called `example` that takes three arguments and returns the first.

When calling a function, arguments not specified are initialized to `null`, and extra arguments are discarded.
The true amount of arguments passed is available in the variable `__ARGC` within function bodies.

A function body may be any valid statement - it doesn't have to be a block! For example, this is valid:

```
fn count() return __ARGC;
```

All defined functions are accessible everywhere in the file.

In order to make a file executable as a program, there must be a `main` function defined within it.
This function must take exactly one argument, being the command line arguments.

This program will run:
```
fn main(_) return;
```

This program will not:
```
fn main() return;
```

The command line arguments contain the filename and arguments past it on the command line, not including the `shrimply` executable.

For example, calling `shrimply printargs.spl one two three` would return `["printargs.spl", "one", "two", "three"]`.

## Globals

Globals are ran before the `main()` function, and are declared with the usual variable declaration statement. See the [[Statements]] page for more details.