This (in-progress) page enumerates candidates for the bundled macros, and justifications for their inclusion (or exclusion).

The discussion of alternatives also makes it useful as a reference for how to do things in Hissp. Some discussion about this is already in the FAQ.

See https://github.com/gilch/hissp/issues/154 for criteria.
## Tier 1:
Python statement replacements. Statement types that were added later in Python's history are more likely to be bloat, and therefore have less justification for inclusion. The first group is all in https://docs.python.org/release/1.4/ref/, the oldest documentation for Python available at python.org.
### Expression statements
Python expressions can be used as statements for their side effects. Top-level forms are normally expression statements in Hissp. The bundled macro for nested expression statements is `progn`, although pretty much any macro with a "body" does this implicitly, as does `lambda`.
### Assignment statements
Does a lot of different things in Python.
It's mostly not too bad in Hissp, but macros do help.
```racket
;; global -- define macro
(.update (globals) : foo 2)
;; attribute -- set! macro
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
;; reassignment -- sn# and set! macros
;; where nested locals wouldn't do
((((lambda (: o (types..SimpleNamespace)
   (setattr o 'foo 2)
   (print o.foo)
   (setattr o 'foo 3)
   (print o.foo))
```
Nested unpacking is harder, and not trivial with a macro either. Hebigo has full Clojure-style destructuring, but this might be too complex for a bundled macro. It's not often used though.
### pass
Python can pretty much use a trivial expression statement here, like `None` or `...`. `pass` is redundant. Lissp is bracketed, so empty bodies are allowed, and conventionally evaluate to the empty tuple `()`.
### del
### print
### return
### raise
### break
### continue
### import
### global
### exec
### if
### while
### for
### try
### def
### class