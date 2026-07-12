This is a cheat sheet, not a tutorial. It's meant to refresh your memory or help you find search terms for the docs, for those familiar with Common Lisp. The `COMMON-LISP` package has nearly a thousand symbols. The tables below only list a selection of those most commonly used.

Alternatives assume your `_macro_` is based on the bundled `_macro_`, as is the default in the REPL. If you're using the prelude, you don't need the `op#` and `i#` tags (aliases for `operator` and `itertools`, respectively).

Help symbols | Alternatives
---|---
`DESCRIBE` | `help`. Metaprograms are stored as attributes of a `_macro_` namespace, so also try `(help _macro_.foo)` (for macros) or `(help _macro_.foo\#)` (for tags).
`DOCUMENTATION` | `inspect..getdoc` (also cleans up indent) or `(getattr foo '__doc__)`. (`help` also shows it.) See also: `inspect..getcomments` (`help`'s fallback for no `__doc__`).
`INSPECT` | `dir`, with attribute access symbols. See also: `inspect.` module.
`APROPOS` | `H#apropos`. Returns an iterator. Combine with `list`, `pprint..pp`, `any-map`, `print`, `next`, `help`, `H#munge`, `H#demunge`, etc. See also: `pydoc`.

Macro characters | Alternatives
---|---
`(` `.` `)` (list) | Same (tuples) but no dotted lists. But see unpacking (`:`/`:*`) and injected templates (`.#`/`` ` ``/`,@`)
`` ` `` `,`/`,@` `(`/`)` (template) | Same, but directly included (qualifiable) symbols get qualified. Use `$#foo` gensym instead or suppress like ``,'foo``.
`'` `;` `"` | Same.* Strings use Python escape syntax. Comments are valid arguments for tagging tokens.
`#\` | No distinct character type in Python. Use a length-1 string instead. See also `"\N{foo}"` [Unicode escape notation](https://docs.python.org/3/reference/lexical_analysis.html#escape-sequences).
`#'` | Not required. Lisp-1 by default. (`_macro_` namespace though.)
`#(`-`)` | `(@`-`)` (list macro)
`#*` | `0b`- (Python binary int notation, unlimited precision). Access with bitwise operators.
`#:` | `$#` (gensym) Only valid in templates. Generates the same symbol only in the same template.
`#.` | `.#` (inject)
`#B` | `0b`- (Python binary int notation). `Q##0b1 0b10`. (`B#`/`b#` makes a bytes.)
`#O` | `0o`- (Python octal int notation). `Q##0o3 0o7`. (`O#` makes a 0-argument lambda.)
`#X` | `0x`- (Python hex int notation). `Q##0xB 0xF`. (`X#` makes a 1-argument lambda.)
`#`n`R` | E.g., `.###int\|12\|base=6`. `Q## .###int\|12\|base=6 .###int\|13\|base=6`.
`#C` | E.g., `5-3j` (Python complex notation), `.###complex Q#5/3 7`, `.##complex imag=Q#5/3`.
`#`n`A` | Lists of lists `(@`-. Tuple-keyed dict `(%`-. Striding slices `[#`. See also: NumPy, etc. 
`#S` | `deftupleonce` and call class object directly. See also: `struct.`.
`#P` | See `pl#`/`pathlib.`, `urllib.`
`#`n`=`/`#`n`#` | Self-referential data compiles as pickle expressions. See also: `.#`.
`#+`/`#-` | Inject (`.#`) a conditional expression that may result in a `hissp.reader..Comment`.
`#\|`-`\|#` | Maybe `_#` structural comment or just use `;;` line comment blocks.

<details><summary>*Hissp has no dedicated symbol type...</summary>

because Python uses strings for that. Lissp has symbol tokens, but they read to str atoms. Lissp munges symbol tokens to allow special characters to be used in Python identifiers. A `\` escape allows characters not normally allowed in symbol tokens, but they still munge.

Similar to Common Lisp's `::` package prefix, fully qualified identifiers in Hissp use `..`. In Python, modules are objects, and you can import them in Hissp using an identifier ending in a `.`. Function identifiers beginning with a `.` are interpreted as an attribute lookup on the first argument (usually the `self` argument of a method). Conventionally, attributes beginning with `_` are not considered exported and usually shouldn't be accessed outside their module (except perhaps in macroexpansions or tests).

Python's `keyword.` module is just another standard library module and its meaning is completely different from Common Lisp's `KEYWORD` package. To reduce confusion, str atoms beginning with `:` are called "control words" rather than keywords in Hissp. These compile to string literals (if not consumed by a macro, as is the typical usage). Python typically interns string literals as an optimization, but this isn't guaranteed in all cases. If you need guaranteed interning behavior, use `:#foo` instead of `:foo`, which is Python's closest equivalent to the `KEYWORD` package. This would read as `unittest.mock..sentinel.foo`, which would always evaluate to the same object.

The `|`-`|` *fragment token* notation is for a str atom, which normally represents Python code, but can be used as raw string data if quoted with `'`. Double the `|` to escape it. Most atomic Python literals work directly as atoms in Lissp, and any Python literal works in a fragment token. Fragment tokens don't munge and don't necessarily represent identifiers.

The `"`-`"` *Unicode token* notation is a shorthand for a fragment token containing a Python string literal, like `|('foo')|` (although a Unicode token can contain literal newlines and a fragment token cannot).
</details>

Assignment symbols | Alternatives
---|---
`SETF` | `set@` (attribute locations) / `set!` (subscript locations)
`DEFCONSTANT`|`define`. Only "constant" by naming convention, otherwise acts like a `set@` with `None` returned. Make a tag if you need inlining.
`DEFVAR`|`defvar`
`DEFPARAMETER`|`define` on a `cxv#ContextVar`, but not recommended (vars cannot be removed, only shadowed). Use `defvar` or `define` instead.
`DEFUN`|`defun`
`DEFSTRUCT`|`deftupleonce`
`DEFMACRO`|`defmacro`
`SET-MACRO-CHARACTER`|`(defmacro foo\#`- to make a tag. These run at the parser level, not the raw character stream. You can tag a fragment (`\|`), Unicode (`"`), or comment-block (`;`) token if you still want to write parsers.
`LET`/`FLET` | `let`/`let` with `lambda`
`LET*` | `let*call` or `my#`
`LABELS` | `my#`. Maybe `let` on a `type`.
`LAMBDA` | `lambda`
⤷`&KEY` | Pair with value after the `:` (definition). Pair with symbol after the `:` (call), or pass positionally as normal.
⤷`&OPTIONAL` | Pair with `None` after the `:` (like `&KEY`). See lambda examples in the Whirlwind Tour.
⤷`&REST` | `:*` pair after the `:`. A `:* :?` pair doesn't accept the rest, but key pairs following it still can't be passed positionally.
⤷`&ALLOW-OTHER-KEYS` | `:**` pair after the `:`. Works like a separate `&REST` pair and results in a dict local.
⤷`&AUX` | `let` inside body (or outside if definition time is fine). Maybe key pairs starting with `_` (convention).
`VALUES` | Not supported in Python. Mutate a list or dict argument or always return a tuple.
`DESTRUCTURING-BIND` | `destruct->`, `my#`, `let*call`
`APPLY` | Use `:*` (or `:**`), after the `:`, as needed, in a call. Use something like `en#X#(\|X[0]\| \|*X[1:-1],*X[-1]\|)` if you need for a HOF.
`FUNCALL` | Not really needed in a Lisp-1. Just call it directly. Use something like `(lambda (f : :* a  :** kw) (f : :* a  :** kw))` for HOF.
`FUNCTION` | Not really needed in a Lisp-1. See also: `proxy#`, `_macro_`.

I/O symbols|Alternatives
---|---
`READ-LINE` | `input`
`READ-FROM-STRING` | `ast..literal_eval` (Python format, literals only.) `X#(-> (H#reader.Lissp) (.reads X) next)` (Lissp format, new reader instance.)
`EVAL` | `eval` (Python expression). `H#evaluate` (Hissp form).
`PRINT` | `print` with `repr`
`PRIN1` | `(ft#partial print : end '')` with `repr`
`PRINC` | `print`
⤷`:stream`| `file` (for `print`)
`FORMAT` | `.format` (of `str`)
`WITH-OPEN-FILE` | `enter` (from `prelude`) on `open`. See also: `pl#`/`pathlib.`.

For numeric functions, see `math.`, `cmath.`, and `op#`/`operator.`. (The prelude imports everything from `op#`.) Python infix works in `|`-`|`. (See also, `mix`.) `/#` makes a binary operator variadic via a reduce (e.g., `(/#op#add 1 2 3) ; 6`). A number of important functions are built in and normally don't have to be imported (`bn#`/`builtins.`).

Logic symbols|Alternatives
---|---
`TYPEP`|`isinstance` (also used instead of various type predicates, e.g., `NUMBERP`->`X#(isinstance X numbers..Number)`, `STRINGP`->`X#(isinstance X str)`, etc.
`AND`/`OR` | `ands`/`ors`
`NOT` | `not` (unary operator, beware precedence), `op#not_` (function)
`EQ` | `op#is_`
`EQUAL` | `op#eq`
`ATOM` | `X#(not (H#is_node X))` (See also `H#is_control`, `H#is_import`, `H#is_str`, `H#is_symbol`, `H#is_hissp_string`, `H#is_lissp_unicode`, and `H#is_string_literal`)
`NULL` | `X#\|X==()\|`. Possibly `op#is_none` or `op#not_`.
`EVENP`/`ODDP` | `X#\|X%2==0\|`/`X#\|X%2==1\|` (or `(lambda x (op#eq 1 (op#mod x 2)))`, etc.)
`MINUSP`/`ZEROP`/`PLUSP` | `X#\|X<0\|`/`X#\|X==0\|`/`X#\|X>0\|`

Flow symbols | Alternatives
---|---
`PROGN`/`PROG1` | `progn`/`prog1`
`IF` | `if-else` (2 branch only) or `when`. Maybe `cond` if writing a macro that really needs either.
`WHEN`/`UNLESS` | `when`/`unless`
`COND` | `cond`, maybe with `progn`
`CASE` | `case`, maybe with `progn`
`DOLIST` | `any-map` (remember, any truthy result will terminate)
`DOTIMES` | `any-map` on `range`
`DO` | `let-again`
`LOOP` | `/XY#`. Maybe `mix` on a Python comprehension. See also: `Ensue` (from `prelude`), `i#`, `ft#reduce`, `zip`, `map`, `filter`, `my#`.
`MAP` | `map` results in a lazy iterator. Pass it to a result type function, like `(tuple (map`- to make it strict.

Collection symbols | Alternatives
---|---
`ACONS` | `.__ror__` (merges dicts to new dict), but prefer `or_`. See also: `col#ChainMap`.
`ADJOIN` | `.add` (of `set`)
`ASSOC`/`ELT`/`GETF`/`GETHASH`/`NTH` | `!#` or `getitem`, maybe `.__getitem__` (for sequences/mappings). Maybe `i#islice` with `stop` for iterators. Maybe `\|foo[bar]\|`.
`CAR`/`FIRST` | `next` (on iterator). `!#0` (on Sequence).
`CDR`/`REST` | Use iterator again after advancing with `next`. (Get iterator with `iter`.) Maybe `i#islice`. `[##1:]` (slice, for compatible types).
`CONCATENATE` | `i#chain` (makes iterator). `concat` (same types, binary operator). `.extend` (of `list`, in place). `.join` (of `str`).
`CONS`* | `(i#chain (@ first) rest)` (makes iterator). `` `(,first ,@rest) `` (makes tuple).
`COPY-SEQ` | `[#:]` (sliceables). `copy..copy` (general shallow copier). `.copy` (of `list` or `dict`). Or construct again from iterator.
`COUNT` | `op#countOf`, maybe `.count`
`DEFSTRUCT` | `deftupleonce`. Maybe `struct.` if you need to pack into a `bytearray`.
`FIRST` | `!#0` (for sequences). `next` (maybe with default) for iterators. Can use binary tag directly, like `[##0] foo`
`LAST` | `!#-1`
`LENGTH`/`LIST-LENGTH` | `len` (realize lazy iterators into a `list` first)
`LIST` | `en#tuple`, `(\|\|`-`\|\|)`, `` `(,foo ,bar ,etc) ``, `en#list`, `en#set`, `en#frozenset`, `dict`
`MAKE-ARRAY` | `array..array` (specialized to C primitive). Maybe `bytearray` with e.g. `struct.`.
⤷`:dimensions` | `list` of `list`s or `dict` with `tuple` keys for multiple dimensions. Or compute striding index yourself.
`MAKE-HASH-TABLE` | `dict`
`MAKE-SEQUENCE`| `op#mul` on 1-element `list`, `tuple`, `str`, or `bytes`.
`MAPHASH` | `i#starmap` over `.items` (of `dict`). (Python `dict`s preserve insertion order, but order doesn't affect equality.)
`MEMBER` | `contains`
`PAIRLIS` | `zip`. Maybe passed to `dict` or `.update` (of `dict`).
`POP` | `next` (for iterators). `.pop` (for `list`s)
`POSITION` | `op#indexOf`, maybe `.index`
`PUSHNEW` | probably `.setdefault` (of `dict`)
`PUSH` | `i#chain` (for iterators, returns new object). `.append` (for `list`s, mutates).
`RASSOC` | `next` on a `filter` of `.items` (of `dict`)
`REDUCE` | `ft#reduce`. See also: `/XY#`, `/#`.
`REMHASH`| `op#delitem`, `.pop()` (of `dict`)
`REMOVE`/`REMOVE-IF` | `filter`. Maybe `.remove` (of `list`, in-place, only first occurance).
`REST`/`BUTLAST` | `[#1:]`/`[#:-1]` (for sequences). Also binary tag like `[##1:] foo`. After using `next` on an iterator, it only has the rest.
`REVERSE` | `.reverse` (of `list`, in-place). `reversed` (reverse iterator of a sequence type)
`SEARCH` | `.find` (of `str` and `bytes`). Not implemented for other sequences, but implementation is only a few lines.
`SECOND` | `!#1` (for sequences). Call `next` twice for iterators.
`SOME`/`EVERY` | `any`/`all` on a `map`
`SORT` | `.sort` (of `list`, in-place). `sorted` (returns new list).
`SUBSEQ` | `[#`. `slice` object as a lookup.
`UNION`/`INTERSECTION`/`SET-DIFFERENCE` | `.union`, `.intersection`, `.difference` (of `set` or `frozenset`). `op#or_`, `op#and_`, and `op#sub` work if both operands are setlike (including `.keys` and `.items` of `dict`).
`VECTOR`| `en#list` (mutable, resizable)

*Python doesn't have a native linked list type. Hissp uses tuples instead, which are like immutable arrays. Instead of `CONS`, you could use `||` and be careful to only use pairs: 
```
#> (|| 1 (|| 2 (|| 3 (||))))
(1, (2, (3, ())))
```
<details><summary>or implement a dedicated <code>CONS</code>...</summary>

```lisp
(deftupleonce Cons '(car cdr))

(defun links (: :* xs)
  (/XY#(Cons Y X) (reversed xs) None))

(defun Cons.cars (self)
  (Ensue (lambda (step)
           (setattr step 'Y self.car)
           (when self.cdr (.cars self.cdr)))))

(defun Cons.__repr__ (self)
  (if-else (isinstance self.cdr (|| Cons types..NoneType))
    (.format "links({})" (.join ", " (map repr (.cars self))))
    (.format "Cons({}, {})" self.car self.cdr)))
```
</details>

But Python doesn't include a library of functions you'd need for working with these easily. However, consing is usually used to implement other data structures, like sequences, sets, and associative arrays, which are all types that Python has natively. Hissp programs often use Python's lazy streaming iterators in place of linked lists as well, but remember that these are once-through and stateful.

CLOS symbols | Alternatives
---|---
`DEFCLASS` | `deftypeonce`, preferably. Maybe `type` if you need the `__slots__` optimization (interferes with reloadability). Or `types..new_class`, if a metaclass really needs it.
⤷`:initarg`/`:initform` | `__init__` method, usually. Maybe `__new__` method (if immutable base class). `defaults` argument for `deftupleonce`. Implied by second argument to `dataclasses..make_dataclass` (with `dataclasses..field` for `:initform`). 
⤷`:accessor` / `:reader` / `:writer` | Don't. Start with direct attribute access and upgrade to `@property` when needed.
`MAKE-INSTANCE` | Just invoke the class object like a function.
`SLOT-VALUE` | `getattr`/`setattr`. `foo.bar` symbols, `@#` tags (only for reads). See also: `set@`, `zap@`, `attach`, 
`DEFGENERIC`/`DEFMETHOD` | `@##(ft#singledispatch footype)`/`.register` (of a `ft#singledispatch` function)*
`CLASS-PRECEDENCE-LIST` | `inspect..getmro` (apply to class object).
`STANDARD-CLASS` | `type`
metaclasses | Use `defonce` on the result of invoking a metaclass object instead of `deftypeonce`. A metaclass *instance* can be a valid base class for `deftypeonce`. Many metaclass-like operations can be done with decorators (`@##`/`zap@`) instead. See [Metaclasses (in Python docs)](https://docs.python.org/3/reference/datamodel.html#metaclasses).

<details><summary>*Hissp programs typically attach methods to classes...</summary>

via `(defun FooClass.bar_method`- rather than use `ft#singledispatch`. Double dispatch is possible via a `@##(ft#singledispatchmethod footype)` that is also attached to a class. Double dispatch is usually sufficient (and could perhaps be curried for more), but there are several third-party CLOS-like multiple dispatch libraries available for Python.
</details>

Package symbols | Alternatives
---|---
`IN-PACKAGE` | `hissp..subrepl#` (interactive use). Python modules are normally individual `.py` files, or package directories.
`COMPILE-FILE` | `hissp..refresh#` (interactive use, also reloads), `hissp.reader..transpile_file` (compile only). See also: `hissp..transpile`
`DEFPACKAGE` | Lissp files typically start with a prelude, like `(hissp..prelude)`, or alias(es) like `(hissp..alias H hissp.)`, or create `_macro_` in some other way.
⤷`:export` | `__all__` list. If not specified, all module variables (except starting with `_`) are exported.
⤷`:nicknames` | `alias`. (Remember, it needs to be in the using module's `_macro_` to work there.) Maybe assign some name a module object.
`IMPORT` | Prefer `alias`. Maybe `define` from a fully qualified name (would require separate reload, but see `proxy#` for functions/methods, including `.get` of a context var).
`USE-PACKAGE` | `\|from foo import *\|`. Use cautiously: this overwrites module variables with exports without warning! Also requires a separate reload. Prefer `alias`.
`GENSYM` | `$#` (must be in a `` ` `` template). See also: `sys..intern`.
