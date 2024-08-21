This page is for definitions of terms used in Hissp's documentation that are unique to Hissp or that a Python programmer wouldn't necessarily be expected to know.
<dl>
</dd>

<dt>atom</dt>
<dd> objects of **Hissp (code)** that are not tuples. May appear inside tuples. The empty tuple is also considered an atom for most purposes.
</dd>

<dt>control word</dt>
<dd> an **atom** of type `str` that begins with a colon (`:`) character, or a literal that evaluates to one. Similar to the concept of a "keyword" in other Lisps, but that means something else in Python.
</dd>

<dt>form</dt>
<dd> An object meant for evaluation; a Hissp expression.
</dd>

<dt>fragment</dt>
<dd> an **atom** of type `str` that does not begin with a colon, or a literal that evaluates to one. These are interpreted as Python code in most contexts, with some preprocessing for imports. Imports, identifiers, and their attributes are usually represented using fragments. Compiled string literals usually also come from fragments, either quoted with **quote (special form)**, or from a fragment containing the string literal.
</dd>

<dt>fully-qualified symbol</dt>
<dd> a **fragment** beginning with a **module handle** and accessing a **qualname** in the module. Looks like `foo..bar` or `foo.bar.baz..spam.eggs.bacon`, etc.
</dd>

<dt>Hissp (code)</dt>
<dd> Python data meant for the Hissp compiler, which transpiles it into Python code. The `tuple` and `str` objects have special evaluation rules, but other object types are allowed.
</dd>

<dt>invocation</dt>
<dd> A **form** that looks like a function call. May also be a special form or macro form, which have different evaluation rules.
</dd>

<dt>lambda (special form)</dt>
<dd> a **special form** that represents and compiles to a Python lambda expression.
</dd>

<dt>Lissp</dt>
<dd> A text language that reads into memory as **Hissp (code)**, or the reader which does this. Lissp is one way of representing Hissp code.
</dd>

<dt>macro (form)</dt>
<dd> a form that invokes a **macro (function)** at Hissp compile time, expanding to some replacement **form**, called an **expansion**.
</dd>

<dt>macro (function)</dt>
<dd> A Hissp **metaprogram** meant to run at Hissp compile time.
</dd>

<dt>(macro) expansion</dt>
<dd> the form returned by a **macro (function)**, or the process of invoking a **macro (function)**.
</dd>

<dt>macroexpand</dt>
<dd> a function `hissp.compiler.macroexpand` that invokes a **macro (function)**, or one of several related functions.
</dd>

<dt>metaprogramming</dt>
<dd> writing code that writes code. Also **metaprogram**: a program that writes code.
</dd>

<dt>module handle</dt>
<dd> A special **fragment** that gets preprocessed by the Hissp compiler into an absolute import. Looks like `foo.` or (with packages) `foo.bar.baz.`, etc.
</dd>

<dt>munge / munging</dt>
<dd> The process of making a **symbol (token)** a valid Python identifier by replacing invalid characters with "Quotez" words. The reverse is called "demunging". For example, `-<>>` munges as `Qz_QzLT_QzGT_QzGT_`. Also `hissp.munger.munge` (available as `hissp.munge`) or related functions that do the munging process.
</dd>

<dt>qualname</dt>
<dd> ("qualified name") a path of attribute access from the object's containing module. Python classes and functions can have a `__qualname__` attribute containing (a canonical) one. Can be a single segment for the module's globals.
</dd>

<dt>quote (special form)</dt>
<dd> A one-argument **special form** that suppresses evaluation of its argument, instead interpreting it as data. A quoted fragment results in a string. Module handles aren't processed. A quoted tuple results in a tuple, not the result of an invocation. This does not suppress **tag**s, because that happens at **read time**, before the compiler gets to it.
</dd>

<dt>(Lissp) reader</dt>
<dd> A component used early in the compilation or interpretation of a Lisp, which translates text into data structures representing the abstract syntax trees of the language (such as **Hissp (code)**). **Lissp** and **Hebigo** are examples.
</dd>

<dt>read time</dt>
<dd> an early phase in compilation when the reader translates textual code into **Hissp (code)**.
</dd>

<dt>readerless (function)</dt>
<dd> the function `hissp.compiler.readerless()` that transpiles Hissp code into Python without evaluating it.
</dd>

<dt>readerless (mode)</dt>
<dd> a representation of **Hissp (code)** in the Python Language using mostly literals. May be passed to the **readerless (function)** or directly to an instance of the Hissp compiler.
</dd>

<dt>special form</dt>
<dd> Any type of **invocation** special cased in a Lisp compiler. Hissp has only two: **quote (special form)** and **lambda (special form)**. They look like function calls, but act more like <strong>macro (form)</strong>s. While **control word**s are **forms** and can have special interpretations in certain contexts (including the two special forms), they are not considered special forms in their own right. **module handles** also have a preprocessing rule in the compiler but aren't considered special forms.
</dd>

<dt>symbol (atom)</dt>
<dd> a **fragment** that would evaluate to a Python identifier, or a chain of attribute access separated by dots and possibly starting with a **module handle**, or a literal that evaluates to one of these.
</dd>

<dt>symbol (token)</dt>
<dd> a type of **Lissp** token that is subject to **munging** and would normally read as a **symbol (atom)**.
</dd>

<dt>template quote</dt>
<dd> the `` ` `` built-in reader macro (the equivalent is called "quasiquote" or "syntax quote" in other Lisps) and the **templates** made from them: a **(Lissp) reader** syntax for building **Hissp (code)**. Usually used by **macro (function)** definitions.
</dd>

<dt>tag</dt>
<dd> **Lissp** syntax ending in a `#` that can do extra processing at **read time**. The built-in reader macros (`'`, `` ` ``, `,`, and `,@`) act like tags in most respects. Tag names **munge** like <strong>symbol (token)</strong>s do. Reader macros are not the same thing as <strong>macro (function)</strong>s, which run at Hissp compile time rather than **read time**.
</dd>

<dt>text macro</dt>
<dd> a **macro (function)** that expands to a **fragment** (usually not counting <strong>symbol (atom)</strong>s or fragments containing simple literals) instead of some other form. Effectively, they return Python, rather than Hissp, which makes them opaque to Hissp **metaprogramming**, like pre-expanding, code-walking macros.
</dl>