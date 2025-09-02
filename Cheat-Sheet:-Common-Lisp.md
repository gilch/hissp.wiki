This is a cheat sheet, not a tutorial. It's meant to refresh your memory or help you find search terms for the docs, for those familiar with Common Lisp. The COMMON-LISP package has nearly a thousand symbols. The tables below only list a selection of those most commonly used.

The most important alternative: for `DOCUMENTATION`, use `help`. Hissp is (by default) more of a Lisp-1, so it only needs one argument. But metaprograms are stored as attributes of a `_macro_` namespaces.

Assignment symbols | Alternatives
---|---
`SETF` | `set@` (attribute locations) / `set!` (subscript locations)
`DEFCONSTANT`|`define`. Only "constant" by naming convention, otherwise acts like a `set@` with `None` returned. Make a tag if you need inlining.
`DEFVAR`|`defvar`
`DEFPARAMETER`|`define` on a `cxv#ContextVar`, but not recommended (vars cannot be removed, only shadowed). Use `defvar` or `define` instead.
`DEFUN`|`defun`
`LET` | `let`
`LET*` | `let*from` or `my#`
`LABELS` | `my#`. Maybe `let` on a `type`.
`LAMBDA` | `lambda`
`&KEY` | Pair with value after the `:` (definition). Pair with symbol after the `:` (call), or pass positionally as normal.
`&OPTIONAL` | Pair with `None` after the `:` (like `&KEY`). See lambda examples in the Whirlwind Tour.
`&REST` | `:*` pair after the `:`. A `:* :?` pair doesn't accept the rest, but key pairs following it still can't be passed positionally.
`&ALLOW-OTHER-KEYS` | `:**` pair after the `:`. Works like a separate `&REST` pair and results in a dict local.
`&AUX` | `let` inside body (or outside if definition time is fine). Maybe key pairs starting with `_` (convention).
`VALUES` | Not supported in Python. Mutate a list or dict argument or always return a tuple.
`DESTRUCTURING-BIND` | `destruct->`, `my#`, `let*from`
`APPLY` | Use `:*` (or `:**`), after the `:`, as needed, in a call. Use something like `en#X#(\|X[0]\| \|*X[1:-1],*X[-1]\|)` if you need for a HOF.
`FUNCALL` | Not really needed in a Lisp-1. Just call it directly. Use something like `(lambda (f : :* a  :** kw) (f : :* a  :** kw))` for HOF.

I/O symbols|Alternatives
---|---
`READ-LINE` | `input`
`READ-FROM-STRING` | `ast..literal_eval` (Python format, literals only.) `X#(-> (H#reader.Lissp) (.reads X) next)` (Lissp format, new reader instance.)
`PRINT` | `print` with `repr`
`PRINT1` | `&#(print : end '')` with `repr`
`PRINC` | `print`
`FORMAT` | `.format` (of `str`)

For numeric functions, see `math.`, `cmath.`, and `op#`/`operator.`. (The prelude imports everything from `op#`.) Python infix works in `|`-`|`. (See also, `mix`.) `/#` makes a binary operator variadic via a reduce (e.g., `(/#add 1 2 3) ; 6`). A number of important functions are built in and normally don't have to be imported (`bn#`/`builtins.`).

Logic symbols|Alternatives
---|---
`TYPEP`|`isinstance` (also used instead of various type predicates, e.g., `NUMBERP`->`X#(isinstance X numbers..Number)`, `STRINGP`->`X#(isinstance X str)`, etc.
`AND`/`OR` | `ands`/`ors`
`NOT` | `not` (unary operator), `not_` (function)
`EQ` | `is_`
`EQUAL` | `eq`
`ATOM` | `X#(not (H#is_node X))` (See also `H#is_control`, `H#is_import`, `H#is_str`, `H#is_symbol`, `H#is_hissp_string`, `H#is_lissp_unicode`, and `H#is_string_literal`)
`NULL` | `&#(eq ())`. Possibly `&#(is_ None)` or `not`.
`EVENP`/`ODDP` | `X#\|X%2==0\|`/`X#\|X%2==1\|` (or `(lambda x (eq 1 (mod x 2)))`, etc.)
`MINUSP`/`ZEROP`/`PLUSP` | `X#\|X<0\|`/`X#\|X==0\|`/`X#\|X>0\|`

Flow symbols | Alternatives
---|---
`PROGN`/`PROG1` | `progn`/`prog1`
`IF` | `if-else`/`when`
`WHEN`/`UNLESS` | `when`/`unless`
`COND` | `cond`, maybe with `progn`
`CASE` | `case`, maybe with `progn`
`DOLIST` | `any-map` (remember, any truthy result will terminate)
`DOTIMES` | `any-map` on `range`
`DO` | `loop-from`
`LOOP` | `i#`- functions; `ft#reduce`; `zip`, `map`, `filter`, builtins; maybe `mix` on a Python comprehension.
`MAP` | `map` results in a lazy iterator. Pass it to a result type function, like `(tuple (map`... to make it strict.