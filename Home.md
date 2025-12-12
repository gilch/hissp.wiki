Welcome to the Hissp wiki!

## Getting Started

Try Lissp on Pyodide [directly in your browser](https://jupyterlite.github.io/demo/repl/index.html?toolbar=1&kernel=python&code=_i=__import__;await+_i("micropip").install("hissp");get_ipython().input_transformers_cleanup.insert(0,(lambda+f:lambda+L:f(tuple(L),len(In)))(_i("functools").lru_cache(maxsize=1)(lambda+L,n,i=_i,r=_i("hissp").reader.Lissp(env=vars()):L+if+L[0].startswith(">>>")else(c:=r.compile("".join(L)),print(c,file=i("sys").stderr))[0].splitlines(keepends=1))));_macro_=_i("copy").copy(_i("hissp")._macro_)) with the [Hissp Primer](https://hissp.readthedocs.io/en/stable/primer.html) or the [Lissp Whirlwind Tour](https://hissp.readthedocs.io/en/stable/lissp_whirlwind_tour.html). (The kernel may take a few minutes to load in your browser on slower hardware. It should be cached for next time.) Include the Python prompt (`>>> `) to enter any Python code, but enter the Lissp directly.

See the other wiki pages for how to set up a development environment, and for cheat sheets for those familiar with certain other languages.

## Quick Links
* Explore Hissp's documentation
  * [latest](https://hissp.readthedocs.io/en/latest/index.html)
  * [stable](https://hissp.readthedocs.io/en/stable/)
* Talk about your Hissp experience or get support
  * Hissp Community Chat
    * [Gitter invite](https://gitter.im/hissp-lang/community): Uses your GitHub, GitLab, or X/Twitter account and Element web client.
    * [Matrix invite](https://matrix.to/#/#hissp-lang_community:gitter.im): Log in with a Matrix account and any Matrix client.
  * [Hissp Forum](https://github.com/gilch/hissp/discussions) on GitHub.