Hissp's incremental, REPL-driven approach makes it a good fit for the notebook format.

The Hebigo prototype's REPL is implemented as a Jupyter kernel.
This could work in a notebook as well.

Hissp compiles to Python,
so there are a number of ways to run Hissp in the IPython kernel,
which can be mixed with normal Python code.

### TL;DR

Paste the following into an IPython cell (notebook or console):
```python
from functools import reduce;import hissp;from IPython.core import magic
@magic.register_cell_magic  # https://github.com/gilch/hissp/wiki/Hissp-in-Jupyter-notebooks
def lissp(_,c,d=globals()):return reduce(lambda _,x:eval(hissp.compiler.readerless(x,n)),hissp.reader.Lissp(env=d).reads(c),None)
```
Put a `%%lissp` line at the top of any cell with Lissp code in the same session.

## REPL Inputs

IPython automatically strips the `>>>` and `...` prompts produced by the interactive Python interpreter, meaning you can paste input lines from a session into notebook cells and they will still work.

The Lissp REPL also uses this format, and the Lissp `#> ` and `#..` prompts start with a `#`, which is the character for a Python line comment, so those lines will be ignored. That means you can paste your lines of Lissp input plus their following Python compilation sent to the Python interpreter from a Lissp REPL session (including all the prompts) into a notebook cell running the IPython kernel and it should just work. Jupyter can also export such a notebook as a Python module, and that will also work.

## Script Magic

You can run a Lissp cell via the `lissp` command-line tool as a subprocess by using the `%%script lissp` cell magic.
Globals won't be shared this way,
but you can see the output.
The typical use case is for scripts that only need to interact with the notebook via the filesystem,
for example, by recompiling a separate `.lissp` file to `.py` for import.

You can save the output or run the subprocess in the background and get it through a pipe.
See the [`%%script` documentation](https://ipython.readthedocs.io/en/stable/interactive/magics.html#cellmagic-script) for how.

## Readerless Mode

Hissp code is Python data.
When written mostly using Python's literal notation,
this is called readerless mode.

You can use
```python
eval(hissp.readerless(form, env=globals()))
```
to evaluate a single Hissp form.
The `env` argument is optional,
but setting it to the `globals()` like this allows Python and Hissp to share global definitions.
If you don't set a namespace at all,
`readerless()` will make an empty one every time,
so Hissp won't be able to use previous global definitions either.
### Setting ENV

An alternative is to set the compiler's `ENV` context variable, like so:
```python
import hissp

hissp.compiler.ENV.set(globals())
```
`readerless()` will use that when it's available and the `env` isn't specified.

### Code Wrap Magic

Once defined, code wrap magic can automatically add to a cell's code before running it.

You can use this to evaluate readerless-mode code set to a magic global name
(`FORM`, in this case)
after executing the code in the cell.
For example:
```python
%%code_wrap hissp
__code__
if 'FORM' in globals():
    display(eval(hissp.readerless(FORM, env=globals())))
    del FORM
__ret__
```
This version doesn't do anything if `FORM` isn't set,
and unsets it after use.
While omitted for simplicity, it also requires the following imports:
```python
import hissp
from IPython.display import display
```
Example usage:
```python
FORM = ('print',('quote','Hello, World!',),)
```

### Multiple Readerless Forms

Multiple forms can be wrapped in a `progn`
(or a `(('lambda',(),...,),)`, its expansion)
for use as a single top-level form.
The disadvantage of this approach is that top-level forms are compiled in one shot,
so any macro defined here won't take effect until the next top-level form,
since the entire form has already been compiled by the time the macro is defined.

Calling `readerless()` in a loop works,
but a compiler instance can already process an iterable of forms:
```python
hissp.Compiler(env=globals()).compile(forms)
```
By default, it will evaluate each before compiling the next.
Notice the `env` argument.

## Custom Cell Magic

Simple cell magic is fairly easy to set up in IPython. The minimal implementation of a Lissp cell would be something like the following:
```python
import hissp
from IPython.core import magic

@magic.register_cell_magic
def lissp(_line, cell):
    hissp.reader.Lissp(env=globals(), evaluate=True).compile(cell)
```
Once evaluated in a cell, you can begin any cell with a `%%lissp` line and it will run the rest like a Lissp module.
The use of the `globals()` namespace means that global definitions are shared between the Lissp and Python cells.

### Getting Results

The above implementation always outputs `None`, which will not be shown.
While it's easy to explicitly `print()` any results you want to see,
Jupyter notebook cells also have the concept of an output value,
and may have rendering capabilities more advanced than plain text for certain object types (e.g., Pandas frames).
These are called [rich outputs](https://ipython.readthedocs.io/en/stable/interactive/plotting.html#rich-outputs).
Call `IPython.display.display()` instead of `print()` to display a rich output,
even if it's not the result of the cell.

IPython cell magic definitions can have a return value,
which becomes the result of the cell.
You're free to compute this in any way from the globals or the `line` or `cell` text.

If you prefer to have the result of the last top-level form become the cell output,
which is similar to how the Python cells do it,
the implementation is not much more difficult:
```python
import hissp
from IPython.core import magic

@magic.register_cell_magic
def lissp(_line, cell):
    last = None
    for form in hissp.reader.Lissp(env=globals()).reads(cell):
        last = eval(hissp.readerless(form, env=globals()), globals())
    return last
```
Here, we're reading one top-level form at a time into Hissp,
which we compile and evaluate individually.
If you want to suppress a verbose output, add a `None` as the last form of the cell.

Note the use of `eval()` rather than `exec()`.
This means you can't compile anything to a statement and expect it to work,
but Hissp normally compiles to expressions anyway.
If you need a statement for some reason,
you can't simply inject one at the top level as usual.
Instead, use a Python cell or call `exec()` yourself in the `%%lissp` cell.

Also note that both the reader and compiler need the same `env` argument.
`eval` needs it as well, but it defaults to `globals()` if not specified via argument.
If you need them to use some other namespace, don't omit it.

### Packaging a Custom Magic

See [Defining custom magics](https://ipython.readthedocs.io/en/stable/config/custommagics.html#defining-custom-magics) in the IPython docs.
Note the recommendation about using `%load_ext` rather than registering magics on import directly with the decorator.

A magic defined outside the notebook can't simply use `globals()`,
as that refers to the defining module's, not the calling module's. Do this instead:
```python
@magic.needs_local_scope
def lissp(_line, cell, local_env):
    last = None
    for form in hissp.reader.Lissp(env=local_env).reads(cell):
        last = eval(hissp.readerless(form, env=local_env), local_env)
    return last
```