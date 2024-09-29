TODO: update terminology for new glossary
***
This is a condensed quick reference card or "cheat sheet". It's not intended to be an introduction and may not be comprehensible before you've [read one](https://hissp.readthedocs.io/en/latest/primer.html). See the [Lissp Whirlwind Tour](https://hissp.readthedocs.io/en/latest/lissp_whirlwind_tour.html) for more examples.

## Tuples
A tuple begins with `(` and ends with `)` and may contain elements. They can nest to form syntax tree structures: the inner nodes are nested tuples and the leaf nodes are called atoms. Successive elements in the same tuple may need to be separated with whitespace to tokenize separately, but not always. Indentation is important for legibility. See the [Style Guide](https://hissp.readthedocs.io/en/latest/style_guide.html).

A tuple usually represents a function call but can also be a macro form (for names in a `_macro_` namespace), special form (viz, `quote` and `lambda`), or simply a container for data (e.g., when quoted). See [Bundled macro candidates](https://github.com/gilch/hissp/wiki/Bundled-macro-candidates) for the bundled macro equivalents of other Lisps or Python syntax.

The first element is the function (`.foo` for methods, must have a self). Calls pair arguments with a target:
* `:? foo` no target/positional (implied before the `:`, which is implied at the end if omitted.)
* `:* xs` unpacks args.
* `foo bar` keyword target.
* `:** kvs` unpacks kwargs.

These have analogous meaning in the `lambda` form's parameters tuple, additionally, the optional special `:/` positional pseudo-parameter terminates the positional-only parameters. `:?` means no default value/required.

## Fragments
Fragments read as `str` atoms. The quoted value shows how it could be written in readerless mode.

Fragment Token Type | Example | Quoted value | Notes
---                 | ---     | ---          | ---
Pipe fragment | `\|1 \|\| 2\|` | `'1 \| 2'` | Double `\|` to escape it. Otherwise raw.
Control word | `:control\ word` | `':control word'` | Called "keywords" in other Lisps.
Double-quote token | `"Say \"Cheese!\" \u263a"` | `('Say "Cheese!" ☺')` | May contain newlines, like Python triple-quotes.
Simple identifier | `foo` | `'foo'` | Symbolic value.
Munged identifier | `foo-bar!` | `'fooQz_barQzBANG_'` | "Quotez" characters not allowed in Python identifiers.
Attribute identifier | `foo.bar` | `'foo.bar'` | Chainable: `foo.bar.baz.etc`
Module handle | `foo.` | `'foo.'` | Compiles like `__import__('foo')`
Submodule handle | `foo.bar.` | `'foo.bar.'` | Compiles like `__import__('foo.bar',fromlist='?')`
Fully qualified identifier | `math..tau` | `'math..tau'` | Attribute of (sub)module handle.

## Simple Literals
Lissp's simple literals are spelled the same way as Python. They read as atoms of the appropriate type.
"Literal" means anything [`ast.literal_eval`](https://docs.python.org/3/library/ast.html#ast.literal_eval) can evaluate, but "Simple" excludes the iterable types (which can still be written in pipe-delimited fragments, like any Python expression).

Literal Token Type | Example | Quoted value | Notes
---                | ---     | ---          | ---
`bool` | `True` | `True` | Also, `False`. Subtype of `int`.
`int` | `4_2` | `(42)` | Optional `_`s, like Python.
hex | `0xBAD_F002` | `(195948546)` | Still type `int`. `0b`, `0o` too.
`float` | `-1.6e-2` | `(-0.016)` | `-0.016` also works.
imaginary | `1j` | `(1j)` | Counts as `complex` type.
`complex` | `-12.34e-56+78.98e-76j` | `(-1.234e-55+7.898e-75j)` | The `+` is part of the literal.
`NoneType` | `None` | `None` | `\N\o\n\e` also works. Singleton.
`ellipsis` | `...` | `Ellipsis` | Singleton often used in `slice`.

## Reader Macros
Tags look like atoms that end in a `#`. They're not atoms themselves, but rather compute one, usually by modifying the next one. Four of the seven built in reader macros don't end in `#`, but otherwise act like tags.

Built in Macro | Name | Notes
---            |---   |---
`'` | quote | `'foo` => `(quote foo)`
`` ` `` | template quote | "Quasiquote"/"syntax quote" in other Lisps.
`_#` | discard | The reader omits its result.
`.#` | inject | Evaluate and use result as code.

The template helper built-ins are only valid inside a template.
Template Helper | Name | Notes
---             |---   |---
`,` | unquote | Interpolates.
`,@` | splice unquote | Interpolates and unpacks.
`$#` | gensym | Adds prefix hash. Move using `$`, like `$#self.$foo`.

A normal quote `'` may be called a "hard quote" in some contexts to distinguish it from a `` ` `` template quote. Template quotes each have a unique gensym hash, but an outer hash can be interpolated into a nested template, or made in a completely separate template, saved in a variable, and interpolated later. Template quotes automatically qualify symbols with the handle of the current module (or `builtins`). Suppress for anaphors with a hard quote interpolation: `,'foo`.

Any fully qualified callable plus a `#` is valid as a reader tag. Unqualified tags can be defined in the `_macro_` namespace but must end in a `\#` (i.e., `QzHASH_`).

Tags can take additional arguments by appending more `#`s. Four of them (`####`) is pushing it. By default, these are positional, but special objects can be made with a `Kwarg` helper tag, which ends in `=#`, like `foo=#`. Use `*=#` or `**=#` to unpack. Complicated expressions should just use `.#` on a tuple.

## Comments
Comments lines may be indented and are delimited beginning with some number of `;`s (usually followed by one space) and ending with a newline (or the EOF). A series of contiguous comment lines tokenize as a single object. The reader normally discards these but beware that they can be arguments to reader macros. Try quoting one, then try `(.contents _)`. Proper style uses
* `;` inline
* `;;` form/group
* `;;;` top level
* `;;;;` header

Margin comments use `;`, begin on column 40, and omit the following space on their first line. Using a single `;` for form/group or top level is a common but serious error. Emacs will automatically indent such to column 40 like a margin continuation. See the [Style Guide](https://hissp.readthedocs.io/en/latest/style_guide.html) for details.