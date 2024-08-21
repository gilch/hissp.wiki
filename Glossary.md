This page is for definitions of terms used in Hissp's documentation that are unique to Hissp or that a Python programmer wouldn't necessarily be expected to know.

* **atom**: objects of **Hissp (code)** that are not tuples. May appear inside tuples. The empty tuple is also considered an atom for most purposes.
* **control word**: an **atom** of type `str` that begins with a colon (`:`) character, or a literal that evaluates to one. Similar to the concept of a "keyword" in other Lisps, but that means something else in Python.
* **fragment**: an **atom** of type `str` that does not begin with a colon, or a literal that evaluates to one. These are interpreted as Python code in most contexts, with some preprocessing for imports.
* **Hissp (code)**: Python data meant for the Hissp compiler, which transpiles it into Python code. The `tuple` and `str` objects have special evaluation rules, but other object types are allowed.
* **Lissp**: A text language that reads into memory as **Hissp (code)**, or the reader which does this. Lissp is one way of representing Hissp code.
* **reader**: An early stage in the compilation or interpretation of a Lisp, which translates text into data structures representing the abstract syntax trees of the language (such as **Hissp (code)**). **Lissp** and **Hebigo** are examples.
* **read time**: an early phase in compilation when the reader translates text into **Hissp (code)**.
* **readerless (function)**: the function `hissp.compiler.readerless()` that transpiles Hissp code into Python without evaluating it.
* **readerless (mode)**: a representation of **Hissp (code)** in the Python Language using mostly literals. May be passed to the **readerless (function)** or directly to an instance of the Hissp compiler.
* **tag**: **Lissp** syntax ending in a `#` that can do extra processing at **read time**. The built-in reader macros `'`, `` ` ``, `,`, and `,@` act like tags in most respects.