This is a cheat sheet, not a tutorial. It's meant to refresh your memory or help you find search terms for the docs, for those familiar with Scheme. Not all alternatives are macros. Not all macros are listed, only those that correspond to selected Scheme features.

Scheme Primitive | Alternatives
--- | ---
`lambda` | `lambda`
`if` | `if-else`, `when`
`set!` | `set!`, `set@`, `define`, `my#`.
`include`/`include-ci` | `define` on a fully qualified name.

Scheme Derived Conditional | Alternatives
--- | ---
`cond` | `cond`
`case` | `case`
`and` | `ands`
`or` | `ors`
`when` | `when`
`unless` | `unless`
`cond-expand` | Maybe `.#(cond`- ?

Scheme Derived Binding | Alternatives
--- | ---
`let` | `let`
`let*` | `let*from`. Maybe `my#`.
`letrec`/`letrec*` | `my#`. Possibly `type`.
`let-values` | `let-from`. (Python lacks multiple returns and conventionally returns a tuple instead.)
`let*-values` | `let*from`

Scheme Derived Iterating | Alternatives
--- | ---
`do` | `any-map` with `range`
named `let` | `loop-from`

Other Constructs | Alternatives
--- | ---
`parameterize` | `defvar`/`binding`, `mk#patch`
`guard` | `engarde` (`prelude`)
`begin` | `progn`
`case-lambda` | `lambda` with a `case` inside

Templates are pretty similar to Scheme's quasiquotation: ``` ` ```, `,`, `,@`. Beware that Lissp automatically qualifies symbols (like Clojure). We can still interpolate unqualified symbols though. `$#` does gensyms. Scheme's hygienic macros are not implemented, but we do have `defmacro`.

We don't have `delay`, `force`, or `delay-force` either. Python 3 uses lazy mutable iterators pervasively. They can be split with `tee`, but the results are still mutable iterators. `functools..cache` applied to an `O#` expression might be similar to a `delay`, which we can force by calling it. We needn't bother with the cache bit when the expression is pure (and fast).