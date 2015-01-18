# Compiler Internals

The compiler uses a pull-based pipeline architecture using coroutines. Each stage in the pipeline takes an object representing a compilation unit and does something with it, before passing it on to the next stage via `coroutine.yield`. There are currently the following stages in order:

* reader - takes a path to a blaze source file and reads it
* parser - parses the source to an AST
* definer - builds the compile-time meta-model and resolves imports
* checker - compile-time checks (unresolved symbols, type checking, etc.)
* emitter - produces Lua source code

The pipeline starts with the path of the file to be compiled (passed in via the command line).
The output of the compiler is a single Lua source file which can be run using vanilla LuaJIT.

To make bootstrapping easier, the compiler is written in a simple Object-Oriented style. Most of what the compilation stages do is traverse the AST. To make this easier a visitor base class is provided which the pipeline stages inherit from, which lets each stage implement just the handlers which interest them (the rest are delegated appropriately).

During compilation, a model of the program is constructed. This model represents the universe of all compilation units which have been loaded via `import` statements, as well as the main entry point. This is needed so that static analysis can be done across the entire program without the need for separate files which describe the types and their interfaces.

## Output

The resulting Lua source is a single file which decorates `package.preload` extensively with one entry for each compilation unit:

```Lua
package.preload["./foo.blz"]=assert(loadstring("...", "=./foo.blz"))
```

This solves the problem of needing to calculate a dependency hierarchy between compilation units to ensure that the leaves are evaluated first. The main entry point is then a call to `require` to start the application.

## Source Maps

Each compilation unit associates a Lua table of both line number and symbol name maps. The compiled chunks registered in `package.preload` are wrapped in `xpcall` which uses a predefined error handler which rewrites error messages and stack traces using this information.