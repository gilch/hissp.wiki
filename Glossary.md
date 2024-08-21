This page is for definitions of terms used in Hissp's documentation that are unique to Hissp or that a Python programmer wouldn't necessarily be expected to know.

* **atom**: objects of **Hissp (code)** that are not tuples. May appear inside tuples. The empty tuple is also considered an atom for most purposes.
* **control word**: an **atom** of type `str` that begins with a colon (`:`) character, or a literal that evaluates to one. Similar to the concept of a "keyword" in other Lisps, but that means something else in Python.
* **form**: An object meant for evaluation; a Hissp expression.
* **fragment**: an **atom** of type `str` that does not begin with a colon, or a literal that evaluates to one. These are interpreted as Python code in most contexts, with some preprocessing for imports. Imports, identifiers, and their attributes are usually represented using fragments. Compiled string literals usually also come from fragments, either quoted with **quote (special form)**, or from a fragment containing the string literal.
* **fully-qualified symbol**: a **fragment** beginning with a **module handle** and accessing a **qualname** in the module. Looks like `foo..bar` or `foo.bar.baz..spam.eggs.bacon`, etc.
* **Hissp (code)**: Python data meant for the Hissp compiler, which transpiles it into Python code. The `tuple` and `str` objects have special evaluation rules, but other object types are allowed.
* **invocation**: A **form** that looks like a function call. May also be a special form or macro form, which have different evaluation rules.
* **Lissp**: A text language that reads into memory as **Hissp (code)**, or the reader which does this. Lissp is one way of representing Hissp code.
* **macro**: A Hissp **metaprogram** that runs at Hissp compile time. A macro **form** expands to some replacement form.
* **macroexpand**: a function `hissp.compiler.macroexpand` that invokes a **macro**, or one of several related functions.
* **expansion**: the form returned by a macro, or the process of invoking a macro.
* **metaprogramming**: writing code that writes code. Also **metaprogram**: a program that writes code.
* **module handle**: A special **fragment** that gets preprocessed by the Hissp compiler into an absolute import. Looks like `foo.` or (with packages) `foo.bar.baz.`, etc.
* **munge**/**munging**: The process of making a **symbol (token)** a valid Python identifier by replacing invalid characters with "Quotez" words. The reverse is called "demunging". For example, `-<>>` munges as `Qz_QzLT_QzGT_QzGT_`.
* **qualname**: ("qualified name") a path of attribute access from the object's containing module. Python classes and functions can have a `__qualname__` attribute containing (a canonical) one. Can be a single segment for the module's globals.
* **quote (special form)**:
* **reader**: A component used early in the compilation or interpretation of a Lisp, which translates text into data structures representing the abstract syntax trees of the language (such as **Hissp (code)**). **Lissp** and **Hebigo** are examples.
* **read time**: an early phase in compilation when the reader translates textual code into **Hissp (code)**.
* **readerless (function)**: the function `hissp.compiler.readerless()` that transpiles Hissp code into Python without evaluating it.
* **readerless (mode)**: a representation of **Hissp (code)** in the Python Language using mostly literals. May be passed to the **readerless (function)** or directly to an instance of the Hissp compiler.
* **special form**: Any type of **invocation** special cased in a Lisp compiler. Hissp has only two: **quote (special form)** and **lambda (special form)**. They look like function calls, but act more like **macro**s. While **control word**s are **forms** and can have special interpretations in certain contexts (including the two special forms), they are not considered special forms in their own right. **module handles** also have a preprocessing rule in the compiler but aren't considered special forms.
* **symbol (atom)** a **fragment** that would evaluate to a Python identifier, or a chain of attribute access separated by dots and possibly starting with a **module handle**, or a literal that evaluates to one of these.
* **symbol (token)** a type of **Lissp** token that is subject to **munging** and would normally read as a **symbol (atom)**.
* **tag**: **Lissp** syntax ending in a `#` that can do extra processing at **read time**. The built-in reader macros (`'`, `` ` ``, `,`, and `,@`) act like tags in most respects. Tag names **munge** like **symbol (token)**s do.
* **text macro**: a **macro** that returns a **fragment** (usually not counting **symbol (atom)**s or fragments containing simple literals) instead of some other form. Effectively, they return Python, rather than Hissp, which makes them opaque to Hissp **metaprogramming**, like pre-expansion code-walking macros.