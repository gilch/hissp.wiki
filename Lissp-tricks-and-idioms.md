This page collects tricks and idioms learned from experience that may not be obvious from reading the other docs. Parts may eventually be moved into `docs/`.

## libraries

Hissp is designed to be standalone, requiring only Python itself and its standard library to run its compiled output. If you don't need this feature, it can be really helpful to install a few functional libraries like [`toolz`](https://github.com/pytoolz/toolz/) and [`pyrsistent`](https://pypi.org/project/pyrsistent/) for a more Clojure-like experience. [Hebigo](https://github.com/gilch/hebigo) also has a macro suite, which is compatible with Lissp. It implements equivalents of most Python statements and a Clojure-style destructuring `let`.

## pseudo special forms

While it may look like an identifier, `not` is a reserved word and unary Boolean operator in Python, not a builtin. In the invocation position, Hissp will attempt to compile it like a function call, as if it were an identifier. The resulting Python happens to be valid and also works correctly in simple cases.
```racket
(not foo)
```
```python
not(
  foo)
```
The other Python unary operators (`|+|`, `|-|`, and `|~|`) work for the same reasons. Unlike `not`, they don't look like identifiers, so you need the `||`. (In readerless, these are just `str` atoms.)

This works in the invocation position only, because these are operators, not first-class function objects. You can think of them like special forms instead (although the compiler really isn't treating them specially).

Operators aren't valid as arguments in Python. Use the `operator.` equivalents (`not_`, `pos`, `neg`, and `invert`, respectively) in higher-order functions instead.

You can also make a tuple display (full interpolation) by using `(||`, `||)` brackets. This almost looks like read syntax, but the equivalent readerless using empty `str` atoms works too. 
```racket
(|| (sub 1 1) "a" 'b ||)
```
```python
(
  sub(
    (1),
    (1)),
  ('a'),
  'b',
  )
# => (0, 'a', 'b')
```
Again, not a true special form, because Hissp is not treating this specially. It's compiling like a normal function call, but the function's name happens to be empty. In Python, that looks like a tuple. The trailing `||` is compiling like a normal positional argument, which again, happens to be empty. You only need that to add the trailing comma, which Hissp wouldn't bother including otherwise (and the unary operator trick wouldn't work if it did). Python doesn't need the trailing comma either, unless the tuple happens to be made with a single argument. If you forget it, it's not a syntax error, but the result may not be a tuple either—`(|| 1)` is an int, but `(|| 1 ||)` is a tuple, for example.

Beware that Python's unary operators have much lower precedence than function calls. In complicated expressions, you may be applying them to more than you intended. This is potentially confusing if you're not checking the compiled Python output, which means such code is hard to read. You can force order of operations using parenthesis, like `(|| (not foo))`, but it's usually preferable to use `not_`, `pos`, `neg`, or `invert` in those cases, because those are proper functions. Their fully qualified forms (like `operator..not_`) should always be available, even if you haven't run the prelude.

It's sometimes better to use the template reader macros or `en#tuple` to make data tuples in Lissp. However, the `(||`- form is more concise and also works in readerless mode, so it does have uses.

You can do unpacking the same way as you would in `en#tuple` (or any other function call), but then the trailing `||` needs to be paired (with `:?`), which kind of destroys the illusion that it's part of a special bracket. `(|| : :* "abc"  :? ||)` is `('a', 'b', 'c')`, but without that last pair, it's a syntax error. A `:* ""` pair would also work but might add a little run time overhead. If you know you're going to unpack a single argument (not always the case when metaprogramming), then you're better off using the builtin, like `(tuple "abc")`. If you know you're going to have at least two arguments, then you don't need the trailing `||` at all.

### the `progn` optimization

The compiler replaces a zero-argument lambda that is called immediately, like `((lambda ()`-`))`, with its body. The `progn` macro expands to this type of form, as do many macros with a `body` star arg. Unless you're doing something weird like introspecting stack frames or locals, this has the same behavior with less overhead. This can be thought of as a special case of handling the `lambda` special form, but it is arguably a hidden third special form in its own right, because the compiler has to handle it one level higher in the syntax tree: it's looking for a `(lambda ()`-`)` rather than a `lambda`.

## statements work at the top level

Similar to the unary `not` operator, `(del foo)` happens to work correctly when compiled like a function call, but only at the top level. (Unlike a `not` expression, `del` is a statement.) This can be handy in the REPL but is less useful in modules where you're probably better off using `let` when you need a variable to have limited scope. Similarly, the one-argument forms of `raise` and `assert` can be compiled this way, but they're even less useful at the top level.

Arbitrary Python code (includes statements at the top level) can be injected with `||` fragments or `.#` applied to a string. For embedded languages of nontrivial length, you might find it easier to inject a `<#` comment string than a `""` token.  It's possible to inject arbitrary text this way, including magic comments recognized by other tools, such as a shebang line.

## changing the current module in the REPL

It's kind of hard to use a shell without `cd`. Clojurians are used to using `(in-ns)` to change namespaces in the REPL, but most Pythonistas don't know how to do that (although you can).

In the Lissp REPL, you can use `hissp..subrepl#foo.` to start a subREPL inside module `foo` without losing the current state of your application. Globals saved in the subrepl will become attributes of that module, and functions defined will use that module's globals. Note that starting a subREPL does not clobber the module's `_macro_`. If the module doesn't have an appropriate `_macro_`, then unqualified macro names will not be available. You'll have to use the fully-qualified names instead.

Use EOF (<kbd>Ctrl</kbd>+<kbd>D</kbd>, or <kbd>Ctrl</kbd>+<kbd>Z</kbd> <kbd>⏎</kbd> on Windows) to terminate the subREPL and get back to `__main__` (or wherever you were before), again without losing the state of your application. You can also start a REPL from the command line in a non-main module via
```sh
lissp -ic "hissp..subrepl#foo."
```
(The `-i` will let you drop back into `__main__` after quitting the subREPL.)

The prompt in Clojure's REPL shows the current ns. LisspREPL doesn't, but a long prompt is kind of a pain, especially for multiline entries. Check the `__name__` global if you forget which module you're in, similar to a `pwd` command in shell.

### reloading modules

Reload a module using `(importlib..reload foo.)`. If it's a Lissp module you've been editing, you'll probably want to recompile it first, so `(hissp..transpile __package__ 'foo)`. The convenience tag `hissp..refresh#'foo` will do both. If you're playing with individual forms in your editor, you can usually just paste new versions into the subREPL without recompiling the whole file. `hissp..refresh#` doesn't work on the main module (which would have side effects, and may not have a corresponding compiled Python file anyway), but in a subREPL, you can use `hissp..refresh#:` as a shorthand to refresh the current module.

Reloading runs the module code again, but it doesn't clear the module dict first (and doesn't replace it either). `defonce` is made to take advantage of this. Resources you don't want reloaded can be preserved until you explicitly delete them with e.g., `(del foo)`. You can also keep utility code in a `_#` comment so it won't load with the module and then paste into the REPL as needed. The `_#` can be on its own line, and it can discard a following tuple and everything inside it.

`deftypeonce` is similar, creating a type (class) only on first import. Methods are typically defined externally in their own top-level `defun` forms. Attaching them after the `deftypeonce` means changes to methods are propagated to live instances on a reload. Were methods defined inside the class definition instead (as is typical in Python code), a reload would have to create a new type object unrelated to any live instances.

Beware that removing a definition doesn't remove it on reload. This is often harmless, but you may want to explicitly delete it in the REPL in some cases.

The Python idiom of `if __name__ == '__main__': ...` has an analogue in Lissp: `(when (eq __name__ '__main__) ...)`. Hissp normally executes each top-level form in turn when compiling a program. This is necessary when a macro is used in the same module it is defined in, because macros run at compile time. Usually top-level forms are only definitions, and this is harmless, however, at least one module (typically `__main__`) must also have top-level instructions in order for the application to do anything. The guard can prevent these effects during compilation, when starting a subREPL in the module, or when importing its definitions in other modules, while still allowing the effects to happen when run as main.

If you do want to clear the current module, you can do that with `(.clear (globals))`. However, you can't reload it until you restore `__name__`, because `reload` needs that, so `(.update (globals) : __name__ 'foo)` first.

If you want to clear some other module `foo.`, you can do that more easily with `(delitem sys..modules 'foo)`. The next usage of `foo.` will import it again.

## the prelude is optional

Writing
```
hissp..prelude#:
```
at the top of your Lissp modules will bring the environment up to a basic standard of usability very quickly, and this doesn't require a Hissp installation to run the compiled output. It's great for single-file scripts and implied for `lissp -c` commands. However, it does pollute the module's global namespace with star imports, which is not ideal. A module's interface is not as discoverable (via `dir()`, for instance) if there is more noise to sort through. This can be mitigated somewhat by including a `__all__`, which can be inspected to discover the intended public interface. Some tooling (like IDLE) also respects this (for suggested completions), but it mostly only affects other star imports, which are not best practice in larger projects anyway.

### alias

Even without the prelude, it's still possible to use the other bundled macros via fully-qualified names. Likewise, the prelude imports from the standard library can be replaced with names qualified with `functools.`, `itertools.`, or `operator.`. This doesn't include the inlined "en-" group definitions `engarde`, `enter`, and `Ensue`, however.

The qualifiers can be abbreviated using `alias`, e.g., with
```
hissp..alias##H hissp.
```
at the top of your Lissp module, you can use any of the bundled macros with an `H#:`. With the `:`, an alias tag looks the name up in the module's `_macro_` namespace. Reader macros are also available by passing additional arguments to the alias tag, so examples might look like `H##:b"bytes"`, or `(H#:define foo 2)`. A compiled module using an alias in this way does not require Hissp to be installed either.

### prelude ns

`prelude` operates via an `exec` call and takes an optional `ns` argument, which defaults to the globals, and is passed to `exec`, but could be some other dict. This makes it possible to pick out something without otherwise affecting the current namespace, e.g.,
```
(H#:let (ns (dict)
         ks '(engarde enter Ensue))
  H##prelude ns
  (.update (globals) (zip ks (map ns.get ks))))
```
Alternatively, a project with multiple modules need only expand it in one and the others can import things from there.

## lambda idioms

The bundled `O#` `X#` `XY#` `XYZ#` and `XYZW#` are shorthand for making lambdas with 0-4 positional arguments, which are very common.
These are often combined with a `||` injection to make a function from a Python expression.
`en#X#` makes a variadic lambda. `&#` makes a `functools.partial`.

The `lambda` special form is often written with a symbol in place of a parameter tuple. This is like using the individual characters as positional arguments. Beware of munging; a single character can expand to a much longer munged name. A single colon (the empty control word) can also be used in place of an empty tuple, which is equivalent to `(:)`. `O#` is commonly used instead when available, unless it would be used on a `progn` form.

## python command options

The `python` command has many more options than `lissp`. You can still use these by running `python -m hissp` instead of `lissp`.

For example, `python -O -m hissp -c "(assure 0 truth)"` wouldn't raise an `AssertionError`, but `lissp -c "(assure 0 truth)"` would.

### starting the REPL with the prelude

The prelude is implied for `lissp -c`, so `lissp -ic ""` will run the prelude, run an empty command, and then drop into a REPL. You can alias this in your shell if you like. The default REPL does start with a `_macro_` namespace that includes all the bundled macros, so if you forget, you can always invoke `(prelude)` later, without typing out the fully-qualified name. Note that this replaces your `_macro_` and everything inside, however.

## custom `_macro_` types

The `_macro_` object made by the prelude and by `defmacro` when you don't have one (and thereby `alias` as well) is a `SimpleNamespace` type. A `_macro_` object is only required to present the macro callables to the compiler as Python attributes. For `defmacro` to work, its attributes must be writable as well. Anything with a `__dict__` should basically work, even a simple `(lambda :)`, although a `SimpleNamespace` will have a somewhat better `repr`.

The README demonstrated that in readerless mode, `_macro_` is easy to write using a [class statement](https://github.com/gilch/hissp?tab=readme-ov-file#macros). Other modules could inherit from a macro base class to use it like a common prelude.

A more advanced technique is to override `__getattr__` to compute what a macro name means on the fly, and what names are macros. For example, this could [make Hissp into a Lisp-2](https://github.com/gilch/hissp/pull/254#issuecomment-1909111283), or allow simple syntax (like numbers) embedded in a tag name without using an additional argument.

## zero-argument tags

Any callable could be used as a tag if fully qualified, even if not designed to be a metaprogram. Fully qualified tags can be done with aliases instead. For example, `builtins..float#inf` could be written as `bn##float inf`.

While not often useful, it is possible to pass in zero arguments. `bn#float` just gets the `float` builtin, but `builtins..float#*=()` results in `0.0` (at read time), just as `(float)` would (at run time). One might expect `bn##float *=()` to be `0.0` as well, but it's indistinguishable from `bn#float`, so it's also `float`. You can use `.#(bn#float)` instead.

The obvious use case for zero-argument tags would be for inline constants. But you can just inject a normal global with `.#` if you need something in-lined. Beware that most types don't have a convenient Python notation that could be compiled in and would have to fall back to a pickle expression, which isn't going to be as performant as run-time global lookup, so uses for this are limited.

The other use case would be for a read-time side effect. The Lissp REPL may need to attempt to read a form more than once as it gathers lines so it can tell when the input is complete. For this reason, read-time side effects are discouraged, and when necessary, should at least be idempotent. When writing your own tag metaprograms, it's usually best to take at least one argument, even if you ignore it. Something like `foo#:` is shorter than `foo#*=()`.