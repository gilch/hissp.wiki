Python Statement | Alternatives
--|--
(expression statements) | `progn`, many macros with a `body` arg
`=` (simple assignments) | `let` (locals), `define`
`foo = bar =` (chained assignments) | `set@`, `set!`
`foo, bar =` (unpacking assignments) | `let-from`, `let*from`, `destruct->`, `my#`
`+=`, etc. (augmented assignments) | `zap!`, `zap@`
`pass` | Not required. `None`, `()`, empty body.
`del` | `del` (at top level), `delitem`, `delattr`
`return` | Not required. Rewrite to tail position.
`raise` | `throw`
`from` (in `raise`) | `throw-from`
`break` (in `for`) | truthy tail in `any-map` or `any*map` (rewrite to tail position)
`break` (in `while`) | predicate in `takewhile`, don't continue in `recur-from` or `Ensue`
`continue` | Not required. Rewrite to tail position.
`import foo` | `.#"import foo"` (at top level), `foo.` (module handle)
`import foobar as fb` | `.#"import foobar as fb"` (at top level), `(define fb foobar.)`, `(alias fb foobar.)`
`global` | `define`
`if` | `when`
`else` (in `if`) | `if-else`
`elif` | `cond`
`else` (in `for`) | `any-map`/`any*map` as `unless` condition
`else` (in `while`) | `loop-from` result as `when` or `unless` condition
`try` | `engarde`
`finally` | context manager decorators. `engarde`
`except` | `Ensue` `X` attribute, `engarde`
`else` (in `try`) | `engarde` result as `when` or `unless` condition
`def` | `defun`
`@` (decorators) | `:@##` on a `def`- macro, `zap@` afterward
(annotations) | Mutate `__annotations__` as needed.
`class` | `type`, `types..new_class`, `deftypeonce`/`defun`/`define`, etc.
`assert` | `assure` (also consider `avow`)
`yield` | `Ensue` `Y` attribute
`yield from` | `Ensue` `Y` & `F` attributes.
`with` | `ContextDecorator`, `enter`
`nonlocal` | Not applicable (locals are single assignment in standard Hissp). Use `my#` attributes instead.
`async`/`await` | `types.coroutine` with `Ensue`
`match` | `destruct->`, sort of. Combine with `cond`, etc. or polymorphism (e.g. `@singledispatch`).