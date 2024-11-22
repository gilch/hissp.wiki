Clojure Special Forms | Alternatives
---|---
`def` | `define`
`if` | `if-else`/`when`
`do` | `progn`
`let*` | `let`
`let` | `let*from` (simple destructuring and self-shadowing), `destruct->` (full destructuring)
`letfn` | `my#`. Maybe `type`.
`quote` | Same: `quote`/`'`.
`var` | `proxy#`, See also: `defvar`, `contextvars`.
`fn` | `lambda`, `fun`
`loop`/`recur` | `loop-from`/`recur-from`
`set!` | `set!` (items), `set@` (attributes)
`throw` | `throw`. See also: `throw-from`.
`try` | `engarde` (`prelude`)
`monitor-enter`/`monitor-exit` | Maybe `enter` (`prelude`) combined with the `threading` module and locks. Not really used in "user"-level Clojure.

Clojure Special Forms | Alternatives
---|---
`->`/`->>` | `->`/`-<>>`
`.` | `(.bar self ...)` (methods), `foo.bar` (attribute from identifier), `@##'` (attribute lookup tag), `getattr` (builtin function)
`..` | `foo.bar.baz` (from identifier) or `->` with `@#'`, like `(-> foo @#'bar.baz)`
`alias` | `alias`
`amap` | `map` and `array.`
`and` | `ands`
`areduce` | `/#`, `/XY#`, `functools..reduce`
`as->` | `-<>>` with `:<>`. Maybe combined with `my#` or `X#` for repeats.
`assert` | `assure`. See also: `avow`.
`binding` | `binding` (see `defvar`, `contextvars`). Maybe `unittest.mock.patch` (like `with-redefs`).
`bound-fn`/`bound-fn*` | ???
`case` | `case`
`comment` | Useless? Try `()_#(`-`)` or similar. Trivial to implement yourself.
`cond` | `cond`
`cond->`/`cond->>` | ???
`condp` | ??? (maybe just use `cond`?)
`declare` | `(define foo None)`, probably. Python mostly doesn't need it, but it affects template quotes, which mostly work anyway.
`definline` | ??? ("Experimental" in Clojure?)
`definterface` | `abc.`, probably. Python is not Java.
`defmacro` | `defmacro`
`defmethod`/`defmulti` | ... TODO: finish table.