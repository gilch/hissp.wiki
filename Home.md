Welcome to the Hissp wiki!

## Quick Links
* Explore Hissp's documentation
  * [latest](https://hissp.readthedocs.io/en/latest/index.html)
  * [stable](https://hissp.readthedocs.io/en/stable/)
* Talk about your Hissp experience or get support
  * [Hissp Community Chat](https://gitter.im/hissp-lang/community)
  * [Hissp Forum](https://github.com/gilch/hissp/discussions)

## Getting Started

Try Lissp on Pyodide [directly in your browser](https://jupyterlite.github.io/demo/repl/index.html?toolbar=1&kernel=python&code=i=__import__;await+i("micropip").install("hissp");get_ipython().input_transformers_cleanup.insert(0,(lambda+f:lambda+L:f(tuple(L)))(i("functools").lru_cache(maxsize=1)(lambda+L,i=i,r=i("hissp").reader.Lissp(env=vars()):L+if+L[0].startswith(">>>")else(c:=r.compile("".join(L)),print(c,file=i("sys").stderr))[0].splitlines(keepends=1))));_macro_=i("copy").copy(i("hissp")._macro_);del+i) with the [Hissp Primer](https://hissp.readthedocs.io/en/stable/primer.html) or the [Lissp Whirlwind Tour](https://hissp.readthedocs.io/en/stable/lissp_whirlwind_tour.html). Include the Python prompt (`>>> `) to enter any Python code, but enter the Lissp directly.

You can learn Hissp entirely in-browser via [the documentation](https://hissp.readthedocs.io/en/stable/) and [Jupyterlite Lab](https://jupyter.org/try-jupyter/lab/), or install the `hissp` package locally from PyPI in a Python environment. Parinfer is recommended for editing Lisp. It's probably easiest to set up in the [Pulsar](https://web.pulsar-edit.dev/packages/parinfer) editor.

See the other wiki pages for how to set up Emacs or a Jupyter notebook for Hissp development, and for cheat sheets for those familiar with certain other languages.