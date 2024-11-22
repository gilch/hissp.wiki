Clojure Special Forms | Alternatives
---|---
`def` | `define`
`if` | `if-else`/`when`
`do` | `progn`
`let*` | `let`
`let` | `let*from` (simple destructuring and self-shadowing), `destruct->` (full destructuring)
`letfn` | `my#`. Maybe `type`.
`quote` | Same: `quote`/`'`.
`var` | `defvar`, `contextvars`
`fn` | `lambda`, `fun`
`loop`/`recur` | `loop-from`/`recur-from`
`set!` | `set!` (items), `set@` (attributes)
`throw` | `throw`. See also: `throw-from`.
`try` | `engarde` (`prelude`)
`monitor-enter`/`monitor-exit` | Maybe `enter` (`prelude`) combined with the `threading` module and locks. Not really used in "user"-level Clojure.
