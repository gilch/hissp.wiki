## docstrings
Lambda forms don't have docstrings (because Python lambdas don't either). However, you can `attach` one afterwards as the `__doc__` attribute.
This includes lambdas used as methods in a `deftype` or in top-level function definitions.

## munging
Targets are not evaluated in the `case` macro, similar to a `quote` form. If you need a str target, you can use a symbol if it's an identifier. If it's not you can inject a Lissp string literal.

## tuple and str are special
Most types in Hissp represent themselves, but the `tuple` and `str` types have special evaluation rules. You can't just use them literally. Tuples are forms and `str`s are raw Python code (with some preprocessing).

### there is only str
There are no separate string/symbol/keyword types like in other Lisps. For each of these, Hissp proper only has `str`s. Control words, symbols, and string literals are reader-level concepts. They exist in Lissp, but not Hissp proper. A quoted Lissp string literal (like `'"foo"`) gives you a `str` containing the Python code for a Python string literal (like `"('foo')"`). This is surprising if you expect Lissp string literals to represent themselves like the other types. You have to use inject (`.#`) on a Lissp string literal for that (or a symbol if it happens to be a valid identifier, otherwise it would munge). This also applies to quoted tuples containing Lissp string literals. E.g. `'("spam" "ham" "eggs")` compiles to (the equivalent of) `("('spam')", "('ham')", "('eggs')")`, not `('spam', 'ham', 'eggs')` as one might expect. But ``` `(,"spam" .#"ham" eggs)``` does.