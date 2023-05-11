[Under construction]

## Changing modules in the REPL

It's kind of hard to use a shell without `cd`. Clojure users are used to using `(in-ns)` to change namespaces in the REPL.

In the Lissp REPL, you can use `(hissp..interact (vars foo_module.))` to start a subrepl inside another module without losing the current state of your application. Globals saved in the subrepl will become attributes of that module, and functions defined will use that module's globals.

Use `C-d` (or enter `C-z` on Windows) to terminate the subrepl and get back to `__main__` (or wherever you were before). You can also start a REPL in a non-main module via
```sh
lissp -ic "(hissp..interact (vars sys.))"
```
(The `-i` will let you drop back into `__main__` after quitting the subrepl.)

The prompt in Clojure's REPL shows the current ns. Having a long prompt is kind of annoying for multiline entries though. Check the `__name__` global if you forget which module you're in, similar to a `pwd` command in shell.

You can reload a module using `(importlib..reload foo_module.)`. If it's a Lissp module, you probably want to recompile it first. If you're playing with individual forms, you can usually just paste them into the subrepl.

Reloading runs the module code again, but it doesn't clear the module dict first.

## bundled macro idioms

`en#X#` makes a variadic function.

