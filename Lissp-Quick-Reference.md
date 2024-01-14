## Tuples
A tuple begins with `(` and ends with `)` and may contain elements. They can nest to form syntax tree structures: the inner nodes are nested tuples and the leaf nodes are called atoms.

## Fragments
Fragments read as `str` atoms. 

Fragment Token Type | Example | Quoted value | Notes
---                 | ---     | ---          | ---
Pipe token | `\|1 \|\| 2\|` | `'1 \| 2'` | Double `\|` to escape it.
Control word |
Double-quote token |
Simple identifier
Attribute identifier
Module handle
Submodule handle
Fully qualified identifier

## Simple literals
Lissp's simple literals are spelled the same way as Python. They read as atoms of the appropriate type.
* singletons
* bool
* int
* float

## Reader macros
Tags end in a `#`. They're not atoms themselves, but rather modify the next one.

## Comments
Comments lines begin with `;` and end with a newline (or the EOF). A series of contiguous comment lines tokenize as a single object. The reader normally discards these, but they can be arguments to reader macros. Try quoting one.