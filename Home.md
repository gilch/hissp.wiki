Welcome to the Hissp wiki!

## Quick Links
* Explore Hissp's documentation
  * [latest](https://hissp.readthedocs.io/en/latest/index.html)
  * [stable](https://hissp.readthedocs.io/en/stable/)
* Talk about your Hissp experience or get support
  * [Hissp Community Chat](https://gitter.im/hissp-lang/community)

## Getting Started

Try Lissp on Pyodide [directly in your browser](https://jupyterlite.github.io/demo/repl/index.html?theme=JupyterLab%20Light&toolbar=1&kernel=python&code=import%20micropip%3Bawait%20micropip.install%28%27hissp%27%29%3Bget_ipython%28%29.input_transformers_cleanup.insert%280%2C%28lambda%20f%3Alambda%20L%3Af%28tuple%28L%29%29%29%28__import__%28%27functools%27%29.lru_cache%28maxsize%3D1%29%28lambda%20L%3AL%20if%20L%5B0%5D.startswith%28%27%3E%3E%3E%27%29else%28c%3A%3D__import__%28%27hissp%27%29.reader.Lissp%28env%3Dglobals%28%29%29.compile%28%27%27.join%28L%29%29%2Cprint%28c%2Cfile%3D__import__%28%27sys%27%29.stderr%29%29%5B0%5D.splitlines%28keepends%3D1%29%29%29%29) with the [Hissp Primer](https://hissp.readthedocs.io/en/stable/primer.html) or the [Lissp Whirlwind Tour](https://hissp.readthedocs.io/en/stable/lissp_whirlwind_tour.html). Include the Python prompt (`>>> `) to enter any Python code, but enter the Lissp directly.

You can learn Hissp entirely in-browser via [the documentation](https://hissp.readthedocs.io/en/stable/) and [Jupyterlite Lab](https://jupyter.org/try-jupyter/lab/), or install the `hissp` package locally from PyPI in a Python environment. Parinfer is recommended for editing Lisp. It's probably easiest to set up in the [Pulsar](https://web.pulsar-edit.dev/packages/parinfer) editor.

See the other wiki pages for how to set up Emacs or a Jupyter notebook for Hissp development, and for cheat sheets for those familiar with certain other languages.