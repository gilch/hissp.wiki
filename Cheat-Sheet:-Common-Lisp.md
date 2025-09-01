This is a cheat sheet, not a tutorial. It's meant to refresh your memory or help you find search terms for the docs, for those familiar with Common Lisp. The COMMON-LISP package has nearly a thousand symbols. The tables below only list a selection of those most commonly used.

Assignment symbols | Alternatives
---|---
`setf` | `set@` (attribute locations) / `set!` (subscript locations)
`defvar`|`defvar`
`defparameter`|`define` on a `cxv#ContextVar`, but not recommended (vars cannot be removed, only shadowed). Use `defvar` or `define` instead.
`defun`|`defun`
`defconstant`|`define`. Only "constant" by naming convention, otherwise acts like a `set@` with `None` returned.
