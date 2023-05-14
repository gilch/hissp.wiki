## docstrings
Lambda forms don't have docstrings (because Python lambdas don't either). However, you can `attach` one afterwards as the `__doc__` attribute.
This includes lambdas used as methods in a `deftype` or in top-level function definitions.

Module-level docstrings work the same as Python though.

## munging
Targets are not evaluated in the `case` macro, similar to a `quote` form. If you need a str target, you can use a symbol if it's an identifier. If it's not, you can inject a Lissp string literal instead.

## tuple and str are special
Most types in Hissp represent themselves, but the `tuple` and `str` types have special evaluation rules. You can't just use them literally. Tuples are forms and `str`s are raw Python code (with some preprocessing).

### there is only str
There are no separate string/symbol/keyword types like in other Lisps. For each of these, Hissp proper only has `str`s. Control words, symbols, and string literals are reader-level concepts. They exist in Lissp, but not Hissp proper. A quoted Lissp string literal (like `'"foo"`) gives you a `str` containing the Python code for a Python string literal (like `"('foo')"`).

This is surprising if you expect Lissp string literals to represent themselves like the other types. You have to use inject (`.#`) on a Lissp string literal for that (or a symbol if it happens to be a valid identifier, otherwise it would munge). This also applies to quoted tuples containing Lissp string literals. E.g. `'("spam" "ham" "eggs")` compiles to (the equivalent of) `("('spam')", "('ham')", "('eggs')")`, not `('spam', 'ham', 'eggs')` as one might expect. But ``` `(,"spam" .#"ham" eggs)``` does evaluate to that.

## Lissp string literals are raw
Lissp's string literals are raw by default; they don't process escape sequences. The most common is probably `\n`, but Lissp's string literals can contain literal newlines. If you need them processed the way Python does, you can use a hash string: `#"..."`.

## subscription tag
The `[#` reader macro is optimized for numeric indexing and slicing. It works well. Although it's possible to write any Python code that begins with that prefix, it has to demunge a single `str` to do it. This makes it a poor choice for expressions containing string literals or munged symbols.

E.g., `[#'foo']` seems natural, but tokenizes as the macro `[#`, the macro `'`, and an atom `"foo'`. The correct spelling is `[#\'foo']`, which tokenizes properly. While acceptable style, a `get#"foo"` may be more natural in this case.

Similarly, most Python identifiers work, but something like `[#+]` would result in invalid Python, even if `+` is defined as a global. You'd instead have to use the munged name, like `[#QzPLUS_]`, but even that doesn't work because there's a demunging step, which takes us back to where we started. Instead, a correct spelling double-munges, like `[#Qz81_zPLUS_]`. `Qz81_` demunges to `Q`, and demunging is not recursive, so this works. Don't do this. You almost never have to write munged names yourself, and certainly writing a double-munged name is a bad sign. They're meant to be human-readable, but aren't intended to be human-written. Use something like `get#+` instead. You can also use the `slice` builtin and `->`.