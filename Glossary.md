This page is for definitions of terms used in Hissp's documentation that are unique to Hissp or that a Python programmer wouldn't necessarily be expected to know.

<dl>

<dt>atom</dt>
<dd>
Objects of <strong>Hissp (code)</strong> that are not tuples. May appear inside tuples. The empty tuple is also considered an atom for most purposes.
</dd>

<dt>control word</dt>
<dd>
An <strong>atom</strong> of type <code>str</code> that begins with a colon (<code>:</code>) character, or a literal that evaluates to one. Similar to the concept of a "keyword" in other Lisps, but that means something else in Python. They have special meaning in certain contexts, but otherwise compile to a string literal.
</dd>

<dt>form</dt>
<dd>
An object meant for evaluation; a Hissp expression.
</dd>

<dt>fragment</dt>
<dd>
A token that reads as a <strong>str atom</strong>
</dd>

<dt>fully-qualified symbol</dt>
<dd>
a <strong>str atom</strong> beginning with a <strong>module handle</strong> and accessing a <strong>qualname</strong> in the module. Looks like <code>foo..bar</code> or <code>foo.bar.baz..spam.eggs.bacon</code>, etc.
</dd>

<dt>Hissp (code)</dt>
<dd>
Python data meant for the Hissp compiler, which transpiles it into Python code. The <code>tuple</code> and <code>str</code> objects have special evaluation rules, but other object types are allowed.
</dd>

<dt>invocation</dt>
<dd>
A <strong>form</strong> that looks like a function call. May also be a special form or macro form, which have different evaluation rules.
</dd>

<dt>lambda (special form)</dt>
<dd>
a <strong>special form</strong> that represents and compiles to a Python lambda expression.
</dd>

<dt>Lissp</dt>
<dd>
A text language that reads into memory as <strong>Hissp (code)</strong>, or the reader which does this. Lissp is one way of representing Hissp code.
</dd>

<dt>macro (form)</dt>
<dd>
a form that invokes a <strong>macro (function)</strong> at Hissp compile time, expanding to some replacement <strong>form</strong>, called an <strong>expansion</strong>.
</dd>

<dt>macro (function)</dt>
<dd>
A Hissp <strong>metaprogram</strong> meant to run at Hissp compile time.
</dd>

<dt>(macro) expansion</dt>
<dd>
the form returned by a <strong>macro (function)</strong>, or the process of invoking a <strong>macro (function)</strong>.
</dd>

<dt>macroexpand</dt>
<dd>
a function <code>hissp.compiler.macroexpand</code> that invokes a <strong>macro (function)</strong>, or one of several related functions.
</dd>

<dt>metaprogramming</dt>
<dd>
writing code that writes code. Also <strong>metaprogram</strong>: a program that writes code.
</dd>

<dt>module handle</dt>
<dd>
A special <strong>str atom</strong> that gets preprocessed by the Hissp compiler into an absolute import. Looks like <code>foo.</code> or (with packages) <code>foo.bar.baz.</code>, etc.
</dd>

<dt>munge / munging</dt>
<dd>
The process of making a <strong>symbol (token)</strong> a valid Python identifier by replacing invalid characters with "Quotez" words. The reverse is called "demunging". For example, <code>-<>></code> munges as <code>Qz_QzLT_QzGT_QzGT_</code>. Also <code>hissp.munger.munge</code> (available as <code>hissp.munge</code>) or related functions that do the munging process.
</dd>

<dt>params (tuple)</dt>
<dd>
The first argument to a <strong>lambda (special form)</strong>, representing the lambda expression's parameters. Usually a tuple, but can be any appropriate iterable. Idiomatically a simple <strong>symbol</strong> when normal parameters would be a single letter, or the empty <strong>control word</strong> for no parameters.
</dd>

<dt>pipe fragment</dt>
<dd>
A type of <strong>fragment</strong> delimited with a beginning and ending <code>|</code>. Does not munge.
</dd>

<dt>qualname</dt>
<dd>
("qualified name") a path of attribute access from the object's containing module. Python classes and functions can have a <code>__qualname__</code> attribute containing (a canonical) one. Can be a single segment for the module's globals.
</dd>

<dt>quote (special form)</dt>
<dd>
A one-argument <strong>special form</strong> that suppresses evaluation of its argument, instead interpreting it as data. A quoted <strong>str atom</strong> results in a string. Module handles aren't processed. A quoted tuple results in a tuple, not the result of an invocation. This does not suppress <strong>tag</strong>s, because that happens at <strong>read time</strong>, before the compiler gets to it.
</dd>

<dt>(Lissp) reader</dt>
<dd>
A component used early in the compilation or interpretation of a Lisp, which translates text into data structures representing the abstract syntax trees of the language (such as <strong>Hissp (code)</strong>). <strong>Lissp</strong> and <strong>Hebigo</strong> are examples.
</dd>

<dt>read time</dt>
<dd>
an early phase in compilation when the reader translates textual code into <strong>Hissp (code)</strong>.
</dd>

<dt>readerless (function)</dt>
<dd>
the function <code>hissp.compiler.readerless()</code> that transpiles Hissp code into Python without evaluating it.
</dd>

<dt>readerless (mode)</dt>
<dd>
a representation of <strong>Hissp (code)</strong> in the Python Language using mostly literals. May be passed to the <strong>readerless (function)</strong> or directly to an instance of the Hissp compiler.
</dd>

<dt>special form</dt>
<dd>
Any type of <strong>invocation</strong> special cased in a Lisp compiler. Hissp has only two: <strong>quote (special form)</strong> and <strong>lambda (special form)</strong>. They look like function calls, but act more like <strong>macro (form)</strong>s. While <strong>control word</strong>s are <strong>forms</strong> and can have special interpretations in certain contexts (including the two special forms), they are not considered special forms in their own right. <strong>module handles</strong> also have a preprocessing rule in the compiler but aren't considered special forms.
</dd>

<dt>str atom</dt>
<dd>
An <strong>atom</strong> of type <code>str</code>. These are <strong>control words</strong> if they start with a colon. If not, they are interpreted as Python code in most contexts, with some preprocessing for imports. Imports, identifiers, and their attributes are usually represented using str atoms. Besides <strong>control words</strong>, other compiled string literals usually also come from str atoms, either quoted with <strong>quote (special form)</strong>, or from a str atom containing the string literal.
</dd>

<dt>symbol (atom)</dt>
<dd>
a <strong>str atom</strong> that would evaluate to a Python identifier, or a chain of attribute access separated by dots and possibly starting with a <strong>module handle</strong>, or a literal that evaluates to one of these.
</dd>

<dt>symbol (token)</dt>
<dd>
a type of <strong>fragment</strong> token that is subject to <strong>munging</strong> and would normally read as a <strong>symbol (atom)</strong>.
</dd>

<dt>tag</dt>
<dd>
<strong>Lissp</strong> syntax ending in a <code>#</code> that can do extra processing at <strong>read time</strong>. The built-in reader macros <code>'</code>, <code>`</code>, <code>,</code>, and <code>,@</code> act like tags in most respects, and the remaining three (<code>.#</code>, <code>.#</code>, and <code>$#</code>) look like tags as well. Tag names <strong>munge</strong> like <strong>symbol (token)</strong>s do. Reader macros are not the same thing as <strong>macro (function)</strong>s, which run at Hissp compile time rather than <strong>read time</strong>. Tags are more like Clojure/EDN tags than Common Lisp reader macros in that they get the next parsed object as input, rather than the raw character stream. Unlike Clojure/EDN tags, Lissp tags with additional trailing <code>#</code>s can take a corresponding number of additional parsed objects (without wrapping them in a collection first).
</dd>

<dt>template quote</dt>
<dd>
the <code>`</code> built-in reader macro (the equivalent is called "quasiquote" or "syntax quote" in other Lisps) and the <strong>templates</strong> made from them: a <strong>(Lissp) reader</strong> syntax for building <strong>Hissp (code)</strong>. Usually used by <strong>macro (function)</strong> definitions.
</dd>

<dt>text macro</dt>
<dd>
a <strong>macro (function)</strong> that expands to a <strong>str atom</strong> (usually not counting <strong>symbol (atom)</strong>s or <strong>str atom</strong>s containing simple literals) instead of some other form. Effectively, they return Python, rather than Hissp, which makes them opaque to Hissp <strong>metaprogramming</strong>, like pre-expanding, code-walking macros.
</dd>

<dt>token</dt>
<dd>
One of the 12 lexical units of the Lissp reader. 4 are for error cases, 1 is for whitespace, and 2 are for <code>(</code> and <code>)</code>. The remaining five are comment, macro, string, fragment, and atom.
</dd>

</dl>