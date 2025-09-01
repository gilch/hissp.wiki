This is a cheat sheet, not a tutorial. It's meant to refresh your memory or help you find search terms for the docs, for those familiar with Common Lisp. The COMMON-LISP package has nearly a thousand symbols. The tables below only list a selection of those most commonly used.

Assignment symbols | Alternatives
---|---
`SETF` | `set@` (attribute locations) / `set!` (subscript locations)
`DEFCONSTANT`|`define`. Only "constant" by naming convention, otherwise acts like a `set@` with `None` returned. Make a tag if you need inlining.
`DEFVAR`|`defvar`
`DEFPARAMETER`|`define` on a `cxv#ContextVar`, but not recommended (vars cannot be removed, only shadowed). Use `defvar` or `define` instead.
`DEFUN`|`defun`

I/O symbols|Alternatives
---|---
`READ-LINE` | `input`
`READ-FROM-STRING` | `ast..literal_eval` (Python format, literals only.) `X#(-> (H#reader.Lissp) (.reads X) next)` (Lissp format, new reader instance.)
`PRINT` | `print` with `repr`
`PRINT1` | `&#(print : end '')` with `repr`
`PRINC` | `print`
`FORMAT` | `.format` (of `str`)