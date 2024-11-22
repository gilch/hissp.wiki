See https://github.com/gilch/hissp/issues/154 for criteria. This page is mostly notes for that issue and is out of date.

See the Cheat Sheet pages first, they're current as of Hissp v0.5.0.
***
This (in-progress) page enumerates candidates for the bundled macros, and justifications for their inclusion (or exclusion).

The discussion of alternatives also makes it useful as a reference for how to do things in Hissp. (Some discussion about this is already in the FAQ.) The comparison to Python and macros from other Lisps also makes it useful as a cheat sheet to those familiar with any of those languages.

The bundled macros are meant to be the Busybox of Lisp macros: all of the bare essentials needed to really get things done right there, even in a very restricted environment, but they're not always as capable as the real thing. They're not meant to be the "batteries included" standard library of Lissp. Most of that's on Python, but it can't do macros at all, and the restricted subset Hissp compiles to is much easier to use in the functional style, which is only partially supported by the standard library.

The bundled macros bridge that gap for restricted environments that can't have dependencies, but industrial-strength Lissp should add some libraries to do this stuff. The current best options for that are Hebigo's macro suite, Pyrsistent's data structures, and probably a functional library like Toolz and/or Funcy.

Restricted environments are anywhere adding dependencies might be difficult, such as
* browser pages running Brython or Pyodide, where any dependency increases project complexity and each increases the download time, 
* Python interpreters embedded into other applications,
* precompiled system scripts run with a `python -I` shebang or similar,
* corporate environments that require a lengthy security audit for each new dependency,
* small personal projects to learn Lissp in the first place,
* and maybe Python libraries that depend on Hissp for internal metaprogramming, but don't want to have dependencies themselves for whatever reason. 

Usability in such environments is a major project goal of Hissp, but if something like this doesn't apply to you, go ahead and install some extra libraries. You'll get a lot more out of it.

## Bundled Macros Summary ##

### tier 1: Python statements ###
Macro | Python Statement
---|---
`@#` | `@` (decorators).
`any*map`/`any-map` | `for`/`break`.
`cond` | `if`/`elif`/`else`.
`define` | `=`/`global`, maybe `def`.
`deftype` | `class`.
`assure`/`avow` | `assert`.
`let` | `=`.
`let*from`/`let-from` | unpacking assignments.
`loop-from` | `while`.
`my#` | reassignments. Super useful, and replaces a lot of macros, but maybe bad style?
`prelude` | `try`/`with`/`yield` (`from`). Maybe `async`/`await` too. Execs definition code, rather than inlining it.
`progn` | expression statements.
`set@`/`set!` | place assignments.
`throw`/`throw-from` | `raise` (`from`).
`when` | `if`.
`zap@`/`zap!` | augmented assignments.

### tier 2: Python expressions ###
Macro | Python Expression
---|---
`@` | list `[]`.
`ors` | `or`.
`ands` | `and`.
`#` | set `{...}`.
`<<#` | `"""`/`'''`.
`%` | dict `{}`.
`b#` | bytes `b''`.
`chain#` | for comprehensions.
`i#` | comprehensions.
`if-else` | `if`/`else` expressions.
`op#` | many expressions.

### tier 3: Lisp precedents not in Python ###
Macro | Lisp Precedent
---|---
`O#`/`X#`/`XY#`/`XYZ#`/`XYZW#` | Variant of Clojure's function literals. Arc also has an `X#` equivalent. The first three are very useful. Not sure about the last two.
`->` | in Clojure (and `thread_first` in toolz).
`-<>>` | like `~>>` from Racket but uses `:<>` to mark holes. Similar to `->>` or `as->` from Clojure (and `thread_last` from toolz).
`alias` | in Clojure.
`case` | variations in Arc, Clojure, and Scheme.
`defmacro` | variations in Arc and Clojure.
`defonce` | in Clojure.
`doto` | in Clojure.
`prog1` | variants in Arc and Scheme.
`time#` | in Clojure.
`unless` | in Arc and Scheme. Also `when-not` in Clojure.

### tier 4: too useful to omit ###
Macro | Commentary
---|---
`[#` | mainly slices, but also does chained subscripts/attr lookups after the first one. It uses an injection, so there's some brittleness around that, but should be fairly well contained for most use cases.
`attach` | `=`. Pretty useful in `__init__` and `Ensue` but repeated `set@` also works. Also `doto` on `setattr`s, but that's not as powerful either.
`en#` | list/set, maybe. Less important now, given `@` lists. Combine with `X#` to get variadic lambdas.
`get#` | Item getters. Also useful in `->`.
`spy#` | print debugging. We already have `print`, but this is a bit more useful inside expressions.
`nil#` | Translates falsy to `()`. Honestly one of the weaker candidates, but need more experience with it.

## Tier 1: ##

Python statement replacements. Statement types that were added later in Python's history are more likely to be bloat, and therefore have less justification for inclusion. The first group is all in https://docs.python.org/release/1.4/ref/, the oldest documentation for Python available at python.org.

### Expression statements ###

Python expressions can be used as statements for their side effects. Top-level forms are normally expression statements in Hissp. The bundled macro for nested expression statements is `progn`, although pretty much any macro with a "body" does this implicitly, as does the `lambda` special form.

### Assignment statements ###

Does a lot of different things in Python.
It's mostly not too bad in Hissp, but macros do help.
```racket
;; global -- define macro
(.update (globals) : foo 2)
;; attribute -- set@ macro
(setattr bar 'foo 2)
;; item -- set! macro
(operator..setitem bar 'foo 2)
;; local -- let macro
((lambda (: foo 2)
   (print foo)))
;; simple unpacking -- let-from macro
((lambda (a b : :* c)
   (print c b a))
 "abcdefg")
;; reassignment -- my# and set@ macros
;; where nested locals wouldn't do
((lambda (: my (types..SimpleNamespace))
   (setattr my 'foo 2)
   (print my.foo)
   (setattr my 'foo 3)
   (print my.foo)))
```
Nested unpacking is harder, and not trivial with a macro either. Hebigo has Clojure-style destructuring, but this might be too complex for a bundled macro. The bundled macro for this is `let*from`, which expands to nested `let-from`s, so nested unpacking can be accomplished via intermediate variables. Not quite as nice as Python, but close enough to be usable.

#### Augmented assignments ####

(e.g. `+=`) were added in Python 2.0. The `operator` module has i-operators for these. E.g. `x = operator.iadd(x, y)` is equivalent to `x += y`. Where augmented assignments would do an in-place update, the assignment statement is redundant, and the operator function alone will do. Where it's not redundant, the target (`x` here) has to be repeated, once for the read, and once for the write. The bundled macros for this are `zap!` and `zap@`.

### pass ###

Python can pretty much use a trivial expression statement here, like `None` or `...`. `pass` is redundant. Lissp is bracketed, so empty bodies are allowed, and conventionally evaluate to the empty tuple `()`.

### del ###

Like assignments, this does multiple things.
```racket
;; global, if at top level
(del foo)
;; global
(operator..delitem (globals) 'foo)
;; attribute
(delattr bar 'foo)
;; item
(operator..delitem bar 'foo)
```
You can't really delete locals (which aren't also globals) in Hissp. This mostly doesn't matter because their scope is limited, and you can shadow them with new, nested locals. If you really need a delete to free up memory, the workaround is to use an attr or item instead.

### print ###

Python now has a builtin print function. Use that. For debugging, you can still use `breakpoint()` and step through the compiled code, or use `spy#` to print out the results of subexpressions.

### return ###

Implicit in the lambda form tail position. Early returns make refactoring more difficult, and can always be re-written as tail returns. Clojure gets along fine without it.

### raise ###

Functional style is to propagate recoverable errors through return values rather than exceptions, and library code already raises exceptions for you, so it's rare that you'd need to raise yourself, and when you do, these cases would get run infrequently enough that you can exec it. If you can add dependencies, you can use funcy's `raiser()` or similar.

The `.throw()` method of a _closed_ generator functions as a raise statement. (If it's not closed, a `StopIteration` is converted to a `RuntimeError`.) The easiest way to make a generator is probably `(x for x in'')`, but that would have to be injected, and then closed:
```racket
(doto |(x for x in'')| .close)
```
Since we're injecting anyway, it would be a little more concise to do it all in the inject (The bundled macro for this is `throw`.):
```python
(g:=(x for x in'')).close()or g  # Leaks g.
(lambda g=(x for x in''):g.close()or g)()  # Doesn't, but longer.
```
so the invocation becomes
```racket
(.throw |(g:=(x for x in'')).close()or g| FooException)
```

It is possible to get a generator iterator without an inject. There are a number of generator functions in the standard library that could produce one, e.g. `traceback..walk_tb`.

It's also possible to raise with a mock: `((unittest.mock..Mock : side_effect (ValueError "Oops!")))`, which could also be made into a macro. However, this adds a few extra stack frames to the traceback. Using exec also adds one, but `.throw()` does not if the generator has already been closed.

An empty raise statement raises the last active exception. This is still available via `sys.exc_info`, but `engarde`'s handler always assigns it, so adding this feature to the throw macro would be possible, but there's probably no need for it.

The `raise` `from` statement was added in Python 3.0. `raise foo from bar` is sugar for
```python
foo.__cause__ = bar
raise foo
```
You can write this easily enough in Lissp as `(throw (attach foo : __cause__ bar))`, but you'd have to know this is possible, and both elements have to be instances, not classes, unlike the statement. It's obscure enough and easy enough to mess up to make the `throw-from` macro worth having. If you're avoiding the bundled macros for some reason, you'd best use exec. Note that `__cause__` can also be set to `None`, per [PEP 415](https://peps.python.org/pep-0415/). The `raise`...`from None` statement was added in Python 3.3.

### break ###

`any-map` and `any*map` break when the tail position evaluates to true. As `return`, breaks can always be re-written into the tail position. These basically expand to `any()` called on `map()` with a lambda. See the section on `for`.

### continue ###

As `return`, can always be re-written into the tail position, which would continue anyway. Don't need it.

### import ###

Usually at the top level, so injection works fine `.#"import foo"`. Not really needed given module handles:
```racket
(.update (globals) : np numpy.)
```
The `alias` macro can also abbreviate qualifiers.

If you need a top-level star import, inject it. These are usually a bad idea in larger projects, because they tend to create brittle accidental coupling, make reorganizing imports difficult, and make static analysis difficult, even for humans, but they do have uses. There's a pretty strong case for `from operator import *` in Lissp, for instance. If you do use star imports, consider using explicit exports with `__all__`.

Star imports don't work if they're not at top level, even in Python. (This was removed in Python 3.0.) In that case, you can still exec them into a dict.

Relative import syntax was added in Python 2.5, in order to make absolute imports the default. The module handle system uses absolute imports. If you need relative imports for some reason, you can still use `importlib..import_module`.

Future statements were added in Python 2.1. Hissp targets such a minimal subset of Python that these aren't likely to do anything, but there's no way to predict that. These are only valid at the top level anyway, so if you really need one, inject it.

### global ###

Hissp doesn't need to declare them since global and local assignments are done differently. The macro for assigning globals is `define`. It still does globals when nested in a function.

### exec ###

This is a builtin function now. Use that.

### if ###

Also its `elif` and `else` clauses. The equivalent bundled macros are `if-else`, `cond` and `when`, which are implemented in terms of injected ternary expressions. `cond` (and thereby `if-else`) is a very strong candidate for inclusion. `if-else` might be redundant given `cond`, but it's much closer to the expansion. All the Lisps have equivalents. Spelling out the expansion for `if-else` without a macro is a bit too much, and `cond` is way too much, although a shorter syntax for thunks would go a long way, which is how Smalltalk manages to get along fine without it, but its booleans have methods for it.

The Bundled branching macros are implemented in terms of helper functions using injected branching expressions, `if-else` expands to something like:
```racket
;; like the Python ternary conditional expression,
;; print('yes') if literal_eval(input()) else print('no')

((lambda bca |c()if b else a()|)
 (ast..literal_eval (input))
 (lambda : (print 'yes))
 (lambda : (print 'no)))
```
A similar implementation, using default arguments:
```racket
((lambda
  (: IF (ast..literal_eval (input))
   THEN (lambda : (print 'yes))
   ELSE (lambda : (print 'no)))
 |THEN()if IF else ELSE()|))
```
This is what it takes to spell out a ternary without an inject:
```racket
(operator..getitem
   `(,(lambda : (print 'no))
     ,(lambda : (print 'yes)))
   (bool (ast..literal_eval (input))))
```
The original `if-else` macro was implemented like this.

With a `O#` (thunk), `flip#` (not bundled), list display macro (`@`), operator alias (`op#`), and a not instead of a bool to reverse the order,
```racket
(flip#op#getitem (not (ast..literal_eval (input)))
  (@ O#(print 'yes)
     O#(print 'no)))
```
Better, but it's still too much. And `elif` cases would mean nesting these. A `cond` is worth it. Even with thunk macros, we'd need to define a new function of a boolean and thunks to get to Smalltalk's level:
```racket
(if-else (ast..literal_eval (input)))
  O#(print 'yes)
  O#(print 'no))
```
At this point we may as well define `if-else` as a macro to eliminate the thunks.

There's also `unless`, which is like a negated `when`. Clojure calls it `when-not`, but it's equivalent. The lack of a direct Python equivalent puts it in a lower tier. It's also trivial to work around not having it by using `when` and `not`.

### while ###

Lissp doesn't have a great alternative, because `while` has to reassign locals, something Hissp doesn't like to do. You can get a long way with itertools (especially `takewhile` and `dropwhile`), which has the bundled `i#` alias.

Clojure uses loop/recur instead, which kind of sidesteps the mutation issue. It does have a while, though it's not often used. Scheme has full TCO. Arc has a while too. Looping in CL is ...too complicated.

The bundled `loop-from` macro with a `recur-from` anaphor turned out to not be too difficult to implement. This is a very general looping construct, similar to Clojure's `loop/recur`, but less strict about the tail positioning and without Clojure's destructuring. A while loop is straightforward:
```racket
(loop-from () ()
  (when (input)
    (print ".")
    (recur-from "")))
```
Which is equivalent to
```python
while input():
    print(".")
```
In this very simple case, Python looks much simpler, but typically, a Python while construct will set a variable and update it:
```python
x = 3
while x:
    print(x)
    x -= 1
```
Lissp doesn't look so bad here:
```racket
(loop-from x '(3)
  (when x
    (print x)
    (recur-from (@ (op#sub x 1)))))
```
Python's `while` also has an optional `else` clause like `for` does, to do a default action when a computation has exhausted other possibilities. Most other languages with a while get along fine without it. `loop-from` can return anything, so you can handle it the same way as `any-map` and `any*map`.

Because `recur-from` is a function of one iterable, `en#` is applicable. This is an alternative to using `@`.
```racket
(loop-from x '(3)
  (when x
    (print x)
    (en#recur-from (op#sub x 1))))
```

### for ###

`any-map` and `any*map` are the macros. Ideally, we'd only need one of these that could handle nested unpacking (as Python does), but that's probably too complex for a bundled macro, so there are two simple macros for the common cases.
```racket
(any (map (lambda c (print c))
          "abc"))
(any (itertools..starmap (lambda ic (print i c))
                         (enumerate "abc")))
```
Python's for loops also take an else clause. This is rarely used, but `any` returns `True` if you break, and `False` if you don't, so you can make the loop the condition in the `unless` macro for the same effect.

### try ###

Also its `except`, `finally` and `else` clauses.

The bundled macro is `prelude`, which defines `engarde` and also does some other things, and it's `engarde` that is the `try` replacement.

The `else` clause is not often used, and other languages with exceptions get along OK without it. `engarde` can return a different value in its handlers, so you can use the engarde as the condition in a `when` for the same effect.

The `finally` clause is often better done with a context manager. These can be done as decorators instead. See the section on `with`.

The FAQ also has this example:
```python
from contextlib import ContextDecorator

class Except(ContextDecorator):
    def __init__(self, catch, handler):
        self.catch = catch
        self.handler = handler
    def __enter__(self):
        pass
    def __exit__(self, exc_type, exception, traceback):
        if isinstance(exception, self.catch):
            self.handler(exception)
            return True

@Except((TypeError, ValueError), lambda e: print(e))
@Except(ZeroDivisionError, lambda e: print('oops'))
def bad_idea(x):
    return 1/x

bad_idea(0)  # oops
bad_idea('spam')  # unsupported operand type(s) for /: 'int' and 'str'
bad_idea(1)  # 1.0
```
That's fairly easy to translate to Lissp.

Doing this all inline is probably too complex for a bundled macro. `engarde` in the prelude was the compromise.

### def ###

Hebigo has a better implementation that does renaming better, but it's probably too complex for a bundled macro. You can simply assign a global a lambda.
One quibble is that docstrings don't work in lambdas. You can `attach` them with the bundled macro though:
```racket
(.update (globals)
  : greet
  (attach
    (lambda : (print "Hi!"))
    : __doc__ "Outputs a friendly greeting"))

(help greet) ; Shows docstring.
(greet) ; Outputs friendly greeting.
```

Before Python 3.0, functions could unpack in their parameters. This is unfortunate, because the ability to destructure iterables would have made functions much more useful in a Lisp. Clojure's can do that much, and destructure mappings as well. The documented workaround is to unpack the parameter in an assignment statement at the top of the function body. Unfortunately, this doesn't work in lambdas, so we resort to index lookups for each use.

Hebigo's let can do Clojure-style destructuring, but this is too complex for a bundled macro. The common case is to unpack one layer. The bundled macro for this is `let-from`. Iterable-only destructuring, like Python used to have, would be less complex, but maybe still too much.

One of the reasons for using a `:` separator in parameters tuples instead of simply wrapping pairs in `()` is to reserve the `()` for destructuring in macros built on Hissp's lambda form.

#### decorators ####

Function decorators were added in Python 2.4. These are sugar for higher-order functions and aren't really needed in an expression-oriented language like Hissp, although Hebigo's def is more similar to Python's and includes decorator clauses. In Lissp, you can simply pass the lambda to the decorator before assignment.
```python
@foo(bar)
def baz():
    return ...
```
Would be
```racket
(define baz
  ((foo bar)
   (lambda : ...)))
```
There's also a reader macro for the decorator sugar, which has about the same effect.
```racket
@##(foo bar)
(define baz
  (lambda : ...))
```
Note that `@#` only works on global definitions. Hissp's locals are single-assignment anyway, but it does mean you have to use the former style for methods created at class definition time. You can usually create a class and `attach` them afterwards though.

#### annotations ####

Function argument and return value annotations were added in Python 3.0. The run time effect is the `__annotations__` attribute, which can be set like any other attribute and mutated like any other dict. Lambdas don't get these, but they're still function objects with the `__annotations__` attribute. It's hard to call this essential, but it might be the closest thing Python has to Clojure's metadata, and the standard library makes some use of it. Reader macro support may be warranted, but it might be too complex to bundle.

The common use for these is static type analysis, which can't detect run time mutations of annotations anyway. Re-implementing static type checking is far out of scope for Hissp, although it might still be possible to use Python's static type checkers with .pyi stub files, like typeshed has. It should be possible for a macro to append to a .pyi file at expansion time, but this means either writing types in injected Python syntax or translating to a subset of Python, essentially a new compiler. This is too complex to bundle.

### class ###

Hebigo has a better implementation that handles `super()`, docstrings, and metaclasses properly, but it's too complex for a bundled macro. `deftype` is the simpler macro bundled with Lissp. It's not too bad spelled out though:
```racket
(.update (globals)
 : Point2D
 (type 'Point2D `(,tuple)
  (dict :
   __doc__ "Simple ordered pair."
   __new__ (lambda (cls x y)
             (.__new__ tuple cls `(,x ,y)))
   __repr__ (lambda (self)
              (.format "Point2D({!r}, {!r})" : :* self)))))
```
The macro does save some overhead, but not much. Classes are mostly redundant given dicts and function closures. API inheritance and magic methods are still a problem, but most magic methods are for operator overloading, which Lissp mostly doesn't care about. I don't think Arc and Scheme have classes. Clojure only does for interop, and mostly avoids them otherwise. For the one-file/embedded uses where only the bundled macros are available, you might not need classes at all.

Definitely one of the weaker candidates. On the other hand, the macro is fairly simple and has been stable for some time now. ~~There's probably no need to touch it.~~ https://github.com/gilch/hissp/issues/194

#### decorators ####

Method decorators are just function decorators inside a class. They work the same way. Wrap the lambda used as a method.

Class decorators were added in Python 2.6. They're very similar to function/method decorators. You can call the decorator in between the define and type calls. Hebigo's class macro takes decorator clauses to handle this properly, but the simpler `deftype` does not. Decorators are just sugar. After `(deftype foo ...)`, a `(define foo (foo-decorator foo))` would work. Given the easy workaround, the likely rarity of classes (and further rarity of class decorators) in Lissp code, and the added complexity for `deftype`, it's probably not worth adding to `deftype`. The bundled reader macro for decorator sugar is `@#`. This currently only works on globals, since locals are single-assignment in Hissp anyway.

### assert ###

Added in Python 1.5. `assert foo, bar` is sugar for
```python
if __debug__:
    if not foo: raise AssertionError(bar)
```
Which means
```racket
(when __debug__
  (when (not foo) ; unless
    ((lambda (: ex (AssertionError bar)) ; let
       (exec "raise ex")))))
```
would be equivalent, which seems bad enough to maybe be worth a macro.

CPython can completely omit assertion bytecode when `__debug__` is False, but this is a special-case optimization that only works on the simple `if __debug__:` statement. It doesn't work on `(when __debug__`, which expands to something else. However, if the debug check were done at Hissp's compile time, rather than Python's, a macro can conditionally expand to its argument. Hissp was never really about performance, but assertions are supposed to be costless if you turn them off. This should be a macro, if it's included at all. The bundled macro is `assure`. There's also a version that can't be turned off called `avow`. This is not without precedent, e.g., Rust has two versions like this.

### yield ###

Added in Python 2.3. Also an expression since Python 2.5. See the yield expression section. The `prelude` macro defines an `Ensue` class for this.

### with ###

Python 2.5 added with statements. These are kind of redundant given higher-order functions. Most Python context managers also work as decorators, and you can convert any others. See `contextlib.ContextDecorator` as a mixin. See the section on `def` for function decorators and on `try` for an example use.

You can create your own context managers by defining classes with the requisite `.__enter__()` and `.__exit__()` methods, preferably based on `ContextDecorator`.

Using them as decorators doesn't work if you need the return value of `.__enter__()`, but you can call this yourself, patch on the instance with a no-op (like `lambda self, *a, **kw: self`) and then use as a decorator. This is error-prone enough to maybe be worth a macro or prelude function.

The prelude function is `enter`, and its definition is quite small.

### nonlocal ###

Moot since locals are single-assignment. The usual Python 2 workaround of mutating an attribute or item still works, and (short of injecting `:=`) we have to do this kind of thing for mutable locals in Hissp anyway. The bundled macro for mutable locals is `my#`, usually combined with `set@`.

### async/await ###

Coroutines via `async` statements were added in Python 3.5. They complicate Python's syntax a great deal and duplicate generator syntax. There were better and more general ways of handling this. Python already had preemptive threading (which has a different set of problems). Bifurcating the language into [red and blue functions](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/) was a mistake. Go did this better. Clojure copied it.

Sadly, the ecosystem has already been polluted with red functions. Avoid them if at all possible. Don't add to the problem. Just say no. Maybe write bridge code in Python using threads and import that if you have to touch it.

Lissp can still do async with classes. See `collections.abc` for how. It's awkward.

`await` is basically a `yield from` with the additional check that you give it an awaitable. `Ensue` can do `yield from`, thus it can process awatiables. Generator functions can be made awaitable via `types.coroutine`, and in this way functions returning an Ensue instance can be awaited.

### match ###

And its `case` clauses. New in Python 3.10. This does seem like a good fit for the functional style. Haskell, for example, has something similar. Hissp is currently targeting Python 3.8, so it's really hard to call this essential, but `match`/`case` would have been nice to have in a number of places. Rich Hickey [mentioned](https://gist.github.com/reborg/dc8b0c96c397a56668905e2767fd697f#why-no-pattern-matching) that he liked the destructuring part but not the matching part, which is why destructuring is built into Clojure, but not pattern matching. Macros are certainly powerful enough to do this kind of thing, so there is a Clojure library to do it. Hebigo already has Clojure-style destructuring, and it's already too complex for a bundled macro. (We have to settle for `let*from`.) This plus a `cond` or multiple-dispatch methods come close to pattern matching. This one is probably not happening.

## Tier 2: ##

Python expression replacements. Hissp compiles to a subset of Python expressions. You can pretty much inject these anywhere, so not having them is not as big of a problem. Hebigo mostly does just that, but injections do interfere with code-walking macros and make it difficult to use Hissp subexpressions (although `let` goes a long way). Lissp could use alternatives.

### Atoms ###

Lissp can pretty much handle simple literals already. Identifiers are injected, with some minimal preprocessing. Simple literals work the same as Python. Lissp can't do bytes, but you can inject them, and there's the bundled `b#`, tag which converts a string.

Lissp doesn't require additional parentheses for order of operations, because everything is explicit anyways.

Displays are more of a problem. Tuples are a special case. Lissp can make them with templates.
```racket
;; tuple
`(,1 ,2 ,foo)
;; list
(list `(,1 ,2 ,foo))
;; set
(set `(,1 ,2 ,foo))
```
Dicts are a bit more difficult. If the keys are identifiers (which is common), it's still pretty easy:
```racket
(dict : spam "eggs"  foo 2)
```
If they're not (also fairly common), then it can get uglier:
```racket
(dict `((,"spam eggs" ,42) (,"foo bar" ,foo)))
```
Not terrible for simple cases, but gets awkward when you have to nest them (not rare), and very awkward when you want them in code templates.

The bundled macros for displays are `@`, `#`, and `%`. These are probably worth it, but (as demonstrated) a tuple form alone is sufficient given the builtins. There's also the `en#` reader macro, which might be redundant. It's more generally useful to other callables of one iterable, but using `@` is an alternative, and is what you'd do in Python.

Unpacking generalizations were added in Python 3.5. You can unpack with a splice:
```racket
`(,1 ,@"abc" ,2)
```
Unpacking in dicts is trickier, but still possible:
```racket
(dict `((,1 ,2) ,@(.items spam)))
```
The display macros use `:*` (or `:**` in `%`) to unpack the next element.

String conversions were added in Python 2.1 and removed in Python 3. It does the same thing as the builtin `repr()`. Use that.

#### comprehensions ####

List comprehensions were added in Python 2.0 and generator expressions (genexprs) in 2.4. Dictionary and set comprehensions followed, although these could be expressed easily enough by calling `set` on a genexpr, or `dict` on a genexpr yielding key-value pairs. List comprehension semantics were adjusted to be like `list` called on a genexpr in Python 3 as well. Therefore, a generator expression form is sufficient to implement all of the comprehensions.

Now that the builtin `map()` and `filter()` functions return iterators instead of lists, given lambda forms, they can replace genexprs in simple cases.

Even nested comprehensions are still straightforward. `[[a+x for x in 'xy'] for a in 'ab']` becomes
```racket
(list (map (lambda a (list (map X#(op#add a X)
                                "xy")))
           "ab"))
```

If there are multiple `for`s, like `[a+x for a in 'ab' for x in 'xy']`, you'd need some more advanced itertools. The equivalent Lissp would be `(list (i#starmap op#add (i#product "ab" "xy")))`.

If there's an early filter, like `[a+x for a in 'abracadabra' if a not in 'abr' for x in 'xy']`, then it can go on an input to `product`, like
```racket
(list (i#starmap op#add (i#product (i#filterfalse X#(op#contains "abr" X)
                                                  "abracadabra")
                                   "xy")))
```

If there's a later filter that needs results from multiple iterables, like `[a+x for a in 'abc' for x in 'cba' if a!=x]`, it can go in the lambda if you use a `chain#` and return a list, like
```racket
(list chain#(i#starmap XY#(when (op#ne X Y)
                            (@ (op#add X Y)))
                       (i#product "abc" "cba")))
```
This combination is basically the list monad, which is very general.

Later filters might also skip intermediate loops. Not skipping them by putting the filter last may have unintended side effects. But the list monad pattern is general enough to implement `product` as well. E.g. `(list (i#product "ab" "xy"))` could also be expressed as
```racket
(list chain#(map (lambda a (map X#`(,a ,X)
                                "xy"))
                 "ab"))
```
which would allow intermediate filters.

Cases more complex than these are rare in Python code. Comprehensions that get too hairy are usually converted to generator functions. `Ensue` is an option there; trampolined continuations are also very general.

#### yield expressions ####

Even if you inject it, `yield` converts only the immediately containing function to a generator function, making it incompatible with control-structure macros that expand to lambdas. A deep code-rewriting macro could theoretically implement goroutines like Clojure's core.async did, which can park a function's state on a virtual virtual [sic] machine. It is a goal of Hissp to make this kind of thing (as easy as reasonably) possible, but it's probably too complex for a bundled macro.

Drython did this with threads. That's doable, but threads are much heavier than generators, and (due to nondeterministic behavior from race conditions) threaded code is very error-prone and difficult to test, although the GIL reduces the scope of the problem, but only on CPython (and also makes threading pointless most of the time). The alternative is defining an `Iterable` or `Generator` class. With the standard-library abstract base classes, you only need to implement `__iter__` or `send` and `throw`, respectively, and iterators can usually be made with itertools. We already have the `deftype` macro, but defining a generator class is not nearly as easy as using `yield`.

A macro expanding to a simple skeleton class doesn't help much. You'd typically still have to set up some kind of state machine. A macro expanding to the skeleton class plus some state-machine code might be more useful, but this is getting too complex for a bundled macro. Something like Clojure's `lazy-seq` is more workable. The bundled `prelude` macro defines an `Ensue` class for that. It allows loop/recur-style Hissp code to produce fully-capable lazy generators almost as easily as a Python generator function.

##### yield from #####
Yield-from expressions were added in Python 3.3. These have basically the same problems and solutions. The added ability to extract sub-generator functions would make it possible to use control-structure macros in some cases, but not in others. `Ensue` can also yield from.

#### f-strings ####

Added in Python 3.6. Even if you inject them, the interpolated expressions must be written in Python, so injections are maybe not good enough. Given easy alternatives like `str.format()`, this isn't very important.

It's possible to make f-strings via an `f#` macro similar to the `b#` macro we already have. It would have to do parsing (probably a simple regex) to extract Lissp expressions, and then it would have to compile the text. It's doable, but feels inelegant. The right solution for Lissp is probably something like Clojure's `str` function. Version 0.3 had an `enstr` in the prelude:
```python
def enstr(*xs):return''.join(''.__class__(x)for x in xs)`
```
In Lissp, that could be as simple as
```racket
(define enstr en#X#(.join "" (map str X)))
```
which is not that much harder than importing it.

All sorts of extra Lissp "builtins" could be added to the prelude this way, but where does it end? It's better for these to be a separate library if they aren't essential.

The implementation is trivial enough that enstr could easily be made a macro, but it really feels like it wants to be a function, which makes it weird that you can't pass it to a higher-order function without wrapping it in a lambda first. Again all sorts of Lissp "builtins" could be added this way, and older versions of Lissp had more of these which have since been dropped. An `f#` seems less bad here, but the implementation would be significantly more difficult than the function it replaces. This is probably not worth bundling.

### Primaries ###

Attribute references are built in to symbols and method calls at the Hissp level.
```racket
primary.identifier
```

If you don't want to call the attribute and the primary is not just a symbol, you can still use `let`
```racket
((lambda (: primary primary-expression) ; let expansion
   primary.identifier))
```
which seems long-winded, or the getattr builtin.
```racket
(getattr primary-expression 'identifier)
```
At best, a macro could maybe eliminate the quote here. Doesn't seem worth it, but Clojure has `..`, which can also do calls. Would probably also need to be able to do subscription to make sense on Python, although you can probably work around this using calls alone by calling `__getitem__`. Could use a control word to distinguish these cases. `->` can already do all of this, but only does calls, so it has to spell out getattr.

There is another way, via `operator..attrgettr`
```racket
((operator..attrgettr 'identifier) primary)
```
This seems worse than `getattr`, but a reader macro here is more worthwhile because now it works in `->` about as well as a control word marking a case in the hypothetical `..`. The current recommendation is closer to the `let` solution: `X#X.identifier`.

Subscriptions can be done with `operator..getitem`. There's an `op#` alias for `operator.`, it's also star imported by the prelude. Item getters use `get#`.

Slicings can be done with the `slice()` builtin and a subscription. Probably no _need_ for a macro here, but Python's slice notation is quite good, actually. That makes it tempting to inject, which is an argument for bundling a macro for it. `[#` does that, but via an inject, the one bundled macro that uses one. This one is just too useful to omit. In theory, for typical use cases, it shouldn't be much worse than the chained attrs symbols can have. You just treat it as atomic most of the time, and if it's causing problems for a code-reading macro, switch it to `get#`/`slice`.

Calls are also primaries, but that's built in to Hissp.

### Arithmetic, Bitwise, Comparisons ###

With `operator.`, it's all calls. There's an `op#` alias. Python comparisons can be chained, which is mostly used for intervals. The operator functions don't support that. Probably not worth fixing in the bundled macros. Other languages get by without it, although comparisons in other Lisps are at least multiary. You can inject arithmetic to get infix notation. This is normal in Hebigo, but should only be done for complicated expressions in Lissp. The `XYZW#` series or `en#X#` with subscripts on an injection are easy ways to give injectable short local names to Lissp subexpressions that would be difficult to express in Python, with less overhead than a `let`. Think of it like a `where` expression in Haskell.

```racket
;; |math..tau - 2*math..pi| isn't a valid Python fragment, but this works:
(XY#|X - 2*Y|
 : X math..tau
 Y math..pi)
```

### Boolean ###

`not` happens to work when compiled like a function call. Try it. It's also got an equivalent in `operator.` if you need it for higher-order functions. The others shortcut. Bools are a special case of ints in Python, so the bitwise operators mostly still work on them. That may be good enough in some cases, however, shortcutting `and` and `or` are desirable. The bundled macros for that are `ands` and `ors`, which just use a lambda containing an injected expression with the appropriate number of `and`s or `or`s. When spelled out without injections, these amount to special cases of `if-else` where the condition is also a possible return value. This is difficult enough that macros seem worth it, although writing the injections yourself isn't hard once you know how.

Ternary conditional expressions were added in Python 2.5. The bundled macro for that is `if-else`. It's also used by `cond`. See the section on `if`.

Also, lambdas are at this precedence level. They're one of the Hissp special forms already.

### Assignment := ###

Added in Python 3.8. Avoid injecting `:=` except as an optimization. Like most injections, it interferes with code-walking macros, and because control-structure macros expand to lambdas, the scope may be more limited than you expect, but this can work if you know what you are doing. Note that `let` is already an expression. It may be good enough in some cases. The bundled macros for mutable "locals" are `my#` and `set@`.

## Tier 3: ##

Special forms and macros core to other Lisps, particularly Arc and Scheme (because they're minimalistic), and Clojure (familiarity). PicoLisp is also pretty thoughtfully designed and minimalistic but might be too different as it doesn't even have macros. Needs more research.

### Arc ###

Arc special forms
* `fn` - `lambda`
* `if` - `cond`
* `quasiquote` - `` ` ``
* `quote` - `quote`/`'`
* `assign` - See assignment statement section

Arc assignment macros. Encourages mutations, which maybe should be avoided.
* `=` - `set!`/`set@`
* `wipe` - Use `(set! ... False)` instead. Also see `del` statement section.
* `set` - Maybe not worth it either. Use `(set! ... True)` instead.
* `swap` - Maybe not worth it? Clojure doesn't seem to need it.
* `rotate` - Maybe not worth it?
* `++`/`--` - Equivalents in many other Lisps. Python gets by with `+= 1`/`-= 1` though.
* `zap` - `zap!`/`zap@`.
* `push` - Use Python's `list.append()` etc.
* `pushnew` - Also in Common Lisp. You probably want a set: `#`.
* `pop` - Use Python's `list.pop()` etc.
* `pull` - Makes more sense for linked lists. You probably want `filter()` in Python.

Arc Boolean macros.
* `and` - `ands` Finds first Falsey, else `True`
* `or` - `ors` Finds first Truthy, else `()`.
* `nor` - Maybe not.

Arc iteration macros
* `while` - Probably `loop-from`. See while statement.
* `until` - Just negate the while condition.
* `whilet` - Like using `:=` in while condition. Use `my#`/`set@`.
* `whiler` - Use 2-arg `iter()` in an `any-map`.
* `loop` - `loop-from` again.
* `drain` - call `list` on 2-arg `iter()`.
* `for` - Use `range()` in an `any-map`.
* `repeat` - Use `range()` in an `any-map` and ignore the loop variable.
* `forlen` - Use `len()` in a `range()` with `any-map`.
* `each` - `any-map`.
* `noisy-each` - Progress bars? Maybe not worth it.
* `on` - `any*map` with `enumerate()`.
* `ontable` - `any*map` on `.items()`.

Arc conditional macros
* `iflet` - `my#`/`set@` on a `cond`.
* `when` - `when`
* `whenlet` - `my#`/`set@` on a `when`.
* `unless` - `unless`.
* `case` - `case`.
* `caselet` - `my#`/`set@` on a `case`.
* `check` - `my#`/`set@` on `if-else`.

⭐ Arc has "special syntax" with symbols containing certain characters. Anarki might add a few more. Ssyntax could maybe be parsed from a single symbol and expanded with a reader macro. (Or the components could be passed in as extras, but this seems less compact.) I'm still looking into something like this, taking inspiration from concatenative languages. (Drython also had something like this.)
* `foo:bar` - Thread `->` is kind of similar. This already works in Hebigo. Maybe worth adding.
* `foo!bar` - `.` compiles all the way down to the Python level for attr access, but it's not as general.
* `foo.bar` - `getattr`/`op#getitem`. Maybe worth adding.
* `~foo` - `X#(not foo)`. Maybe worth adding.

Arc has one-argument function literals with `[]` and `_`. The equivalent macro is `X#`.

Arc's list macros are maybe not applicable to Hissp, which is based on tuples instead of linked lists.
* `conswhen`
* `n-of`
* `insort`
* `insortnew`
* `rand-choice`
* `accum`
* `summing`

Arc macro macros.
* `mac` - `defmacro`
* `w/uniq` - `$#`.

Arc string macros.
* `w/bars` - `print` with `sep`.
* `litmatch`/`endmatch` - `str..startswith`, `re..match`, etc.

Arc table macros.
* `obj` - `%`.
* `w/table` - `my#`.

Arc variable macros.
* `do` - `progn`. Implied in `lambda` forms, and thereby in most macros with a body argument.
* `do1` - `prog1`.
* `def` - `define` on a `lambda`. Hebigo has one though.
* `defs` - Do an `.update()` on `globals()`.
* `defmemo` - Use `@functools.lru_cache`.
* `safeset` - Doesn't seem that useful. Probably not worth bundling.
* `with` - `let`.
* `let` - `let` with one binding.
* `withs` - `let*from` or `my#`/`set@`.
* `in` - `op#contains` on a `@`.
* `defhook` - Not clear what these are for. Just use a module.

### Clojure ###

Clojure special forms
* `def` - `define`
* `if` - `if-else`/`when`
* `do` - `progn`
* `let` - `let*from`. Full destructuring may be too complex to bundle, but this can do it layer-by-layer. You can also destructure dicts by converting them to iterables of values with a known order, like `(map foo.get keys)`.
* `letfn` - `my#`/`set@` or `type` with `self`?
* `quote` - `quote`/`'`.
* `var` - Not really applicable to Python's object model, but see `contextvars`.
* `fn` - `lambda`
* `loop`/`recur` - `loop-from`/`recur-from`.
* `set!` - `set!`/`set@`
* `throw` - `throw`. See also, `throw-from`.
* `try` - `prelude`/`engarde`.
* `monitor-enter` / `monitor-exit` - Maybe `prelude`/`enter`. These are synchronization primitive to be avoided in user Clojure code. Use Python's locks if that's required. See the `threading` module.

Clojure core macros
* `->`/`->>` - `->`/`-<>>`.
* `.` - `(.bar self ...)`/`foo.bar`/`X#X.bar`/`getattr`, considered in approximately that order.
* `..` - `->` with `(X#X.foo.bar.etc)`. Clojure docs on `..` also mention `->` as an alternative.
* `alias` - `alias`.
* `amap` - `map`. See `array` module.
* `and` - `ands`, which uses Python truthiness.
* `areduce` - `functools.reduce`.
* `as->` - `-<>>`. Maybe `X#`, `my#`/`set@`.
* `assert` - `assure`
* `binding` - Maybe `contextvars` or `unittest.mock.patch`.
* `bound-fn`/`bound-fn*`
* `case` - `case`.
* `comment` - Trivial implementation, but why not simply `()_#(...)`? May be more useful for alternative readers like Hebigo.
* `cond` - `cond`.
* ⭐ `cond->`/`cond->>`. Needs more research.
* `condp` - Probably `cond`. The :>> makes it complicated. Scheme, Python, and Common Lisp don't appear to have it. Maybe not worth it.
* `declare` - `(define foo None)`, probably. Python mostly doesn't need it, but it does affect template quotes, which try to do the right thing regardless.
* `definline` - Still "experimental" in Clojure. Probably not worth adding now.
* `definterface` - Not really applicable. Python is duck typed and Hissp mostly doesn't support static type checking. But see the `abc` module.
* `defmacro` - `defmacro`.
* `defmethod`/`defmulti` - `deftype`, probably. See also `@functools.singledispatch`. Clojure's approach is arguably superior to these (although not without problems), but given the ready alternatives, it's probably not worth bundling.
* `defn` - `define` on a `lambda`. Hebigo handles this better, but it's more complex. Maybe not worth bundling. Anonymous functions are harder to deal with in stack traces, but any project limiting itself to only the bundled macros ought to be pretty small.
* `defn-` - No such privacy in Python. Just name it using a leading underscore.
* `defonce` - `defonce`.
* `defprotocol` - Maybe `abc`. Python is duck-typed, so interfaces don't apply.
* `defrecord` - `namedtuple`.
* `defstruct` - Kind of obsoleted by `defrecord`.
* `deftype` - `deftype`.
* `delay` - Probably `prelude`/`Ensue`.
* `deref` - `.get()` on a context var. Mostly not really applicable to Python's object model.
* `doseq` - `any-map`.
* `dosync` - Python doesn't have Clojure's STM, and implementing one would be too complex. STM turned out to be not that important in Clojure. But see the `sqlite3` module for how to do transactions in memory. ClojureScript doesn't have STM either, and is arguably a better analogue for Lissp anyway.
* `dotimes` - `any-map` on a `range()`.
* `doto` - `doto`.
* `extend-protocol` - N/A. Duck typed.
* `extend-type` - Maybe `register` from `singledispatch`. Python classes are also mutable.
* `for` - `map`/`filter`/`i#`/`my#`/`set@`. Maybe `Ensue`. Can also inject Python comprehensions, if necessary.
* `future` - `concurrent.futures`
* `gen-class` - `deftype`/`type`/`types.new_class()`/`exec`.
* `gen-interface` - N/A. Duck typed.
* `if-let` - `my#`/`set@` on `if-else`.
* `if-not` - `unless`, `not` on `if-else`. Probably no need.
* `if-some` - `my#`/`set@` and whatever stricter truthiness test you want.
* `import` - various. Python is not Java. See import section.
* `io!` - `progn`. N/A; no STM.
* `lazy-cat` - `i#chain`/`chain#`.
* `lazy-seq` - `prelude`/`Ensue` and maybe `i#tee`—Python's generators are stateful, unlike Clojure's seqs
* `locking` - `prelude`/`enter` with locks from `threading` module.
* `memfn` - N/A, Python methods are already first-class.
* `ns` - `prelude` maybe, and `_macro_`. `alias`. Hissp uses Python's modules to store globals, just like Python.
* `or` - `ors`.
* `proxy`, `proxy-super` - Probably N/A. Not in ClojureScript.
* `pvalues` - See `concurrent.futures`.
* `refer` - `define`/`.#"from ... import ..."`. See import section.
* `refer-clojure` - Probably `prelude`.
* `reify` - `type`, called immediately. Maybe no need?
* `require` - see import section.
* ⭐ `some->`/`some->>` - Could maybe be done with `loop-from`/`recur-from`. Worth considering.
* `sync` - N/A; no STM.
* `time` - `time#`.
* `vswap!` - volatile semantics are not really applicable to Python's object model, since everything is on the heap.
* `when` - `when`
* `when-first` - probably not worth bundling. Python doesn't really have seqs. Iterators wouldn't work. Empty collections are already falsey.
* `when-let` - `my#`/`set@` on `when`.
* `when-not` - `unless`.
* `when-some` - `my#`/`set@` on `when` with an appropriate operator.
* `while` - see while section.

Clojure `with-` macros. Uses `enter`. See the with statement section.
* `with-bindings` - `contextvars.copy_context.run` on a contex var. Or maybe with `unittest.mock.patch`.
* `with-in-str` - with `unittest.mock.patch` on `sys.stdin`, replacing with an `io.StringIO` object.
* `with-local-vars` - `my#`/`set@`. Probably the closest Clojure equivalent to these.
* `with-open` - with `contextlib.closing`. Closable things are often context managers in their own right in Python though.
* `with-out-str` - with `contextlib.redirect_stdout`.
* `with-precision` - with `decimal.localcontext`.
* `with-redefs` - with `unittest.mock.patch`.

### r7rs ###

r7rs primitive expressions  
Besides variables, literals, and calls, a number of special forms are called primitive.
* `lambda` - `lambda`
* `if` - `if-else`/`when`
* `set!` - `set!`/`set@`/`define`
* `include`/`include-ci` - probably `.#"from ... import *"`. See import section.

r7rs derived conditional expressions
* `cond` - `cond`
* `case` - `case`
* `and` - `ands`
* `or` - `ors`
* `when` - `when`
* `unless` - `unless`
* `cond-expand` - Maybe `.#(cond ...`. Maybe not that applicable.

r7rs derived binding constructs
* `let` - `let`
* `let*` - `let*`. This was easy enough to implement, but it's probably a bad idea in Python which has fairly limited stack space compared to most functional languages. `let*from` with as much as possible in parallel or `my#`/`set@`, which doesn't add stack frames, are better alternatives. Removed it.
* `letrec`/`letrec*` - `my#`/`set@` or possibly `type` with `self` arguments.
* `let-values` - `let-from`. Python doesn't really have multiple value returns. The idiom is to return a tuple.
* `let*-values` - `let*from`. Again, this just unpacks. Probably worth keeping despite doubts about `let*`. `let*from` seems less bad because it can do more in parallel, so it wouldn't have to stack as deep.

r7rs `begin` - `progn`. It doesn't splice nested `progn`s though. Maybe not worth doing in the bundled version.

r7rs derived iterating constructs
* `do` - `any-map` with `range`.
* named `let` - `loop-from`.

r7rs derived delayed-evaluation constructs
Used with `promise?` and `make-promise` procedures.
* `delay`
* `force`
* `delay-force`

These don't seem to be that hard to implement, but what we really want are stateless streams (compare to Clojure's `lazy-seq`) and that would take a lot more than these. They're just not that useful by themselves. Python's standard library mostly uses lazy stateful iterators for this kind of thing. It's too bad it's not stateless, but it's maybe not worth fighting it in the bundled macros. For occasional re-use of iterators, there's `itertools.tee`. See also `Ensue` and `lazy-seq` in the Clojure section.

r7rs `parameterize` - Python doesn't exactly have dynamic vars, but `contextvars` may come close. Ordinary attrs/items (including globals) can also be swapped out with `unittest.mock.patch`, which works as a decorator or context manager.

r7rs `guard` - `prelude`/`engarde`.

r7rs quasiquotation - `` ` ``, `,` `,@`. Pretty similar, although Lissp also qualifies symbols like Clojure.

r7rs ⭐ `case-lambda` - Compare with Clojure's multiple-arity function definitions. Python handles this with default arguments, which work fine in Hissp. `case` on `lambda`s work. Seems easier than defaults for macros sometimes, so maybe worth adding?

r7rs hygienic macro constructs. Too complex. Probably not happening. Use `defmacro` and template quotes instead.