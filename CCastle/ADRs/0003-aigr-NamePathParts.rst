.. (C) 2026  Albert Mietus, Part of the CCastle2 project

.. sidebar:: On this page
   :class: localtoc

   .. contents::
      :depth: 6
      :local:
      :backlinks: none

.. _ADR0003:

=======================================
ADR 0003: NamePath and Parts (and IDs)
=======================================

.. adr:: NamePath and Parts (and IDs)
   :ID: ADR_0003
   :Status: Seed (2026/2027)

   Busy

Context and Problem Statement
=============================

Currently, the :mod:`aigr` uses the :class:`~aigr.ID` to store (simple) **names** (aka *symbols*). A few variants
are defined, like :class:`ID.Ref` and :class:`ID.Def`; but that are convenient versions only.

In *Castle Code* we can also use ``dottedNames``, also known as “long-names”.
Strictly speaking that aren't identifiers and shouldn't be stored in an :class:`ID`.

This ADR describe how long-names as ``a.b.c`` are used and the options to store then in AIGR. Then we select one option,
and sketch to route towards it.


Basic cases
***********

Part selection
--------------

A dottedName as ``a.b.c`` usually means the “field ``c``” within a “structure ``b``, within ``a``, where (only) “:samp:`a`”
is an identifier, that should be  known in the current scope (see: :class:`NameSpace`). The other parts are (in compiler
world) often called an “Attribute”, a “Member expression” or simply a *Selector*.

Import
------

In the context of importing (or using) another package, a line as ``import a.b.c`` can be used; here the text-fragment
`a.b.c` looks similar but is fundamentally different!
|BR|
Conceptually, is something like class in a file in a directory. In this case “:samp:`a`” isn't an (known) ID.


Ports an such
-------------

In Castle, an (event)handler is bound to a specific event (or similar) on a specific port, using a syntax as:
``StartSieve.runTo(max) on .control``.
|BR|
Again we see a dottedName notation. Here, ``StartSieve`` is the name of a (known) :class:`Protocol`, that holds the
:class:`Event` ``runTo``. And we see the :class:`Port` ``control`` from the current :class:`Component` “``self``” --- in CastleCode it
is allowed to *skip* “self”, and start an dottedName with a dot.

To connect ports a similar construct is used:
``.generator.outlet = .finder.newPrime;`` *(notice the symmetric ‘=’ means connect; the asymmetric ‘:=` means assign)*.
|BR|
Here we see the dottedName notation again, with the auto-self option. ``self.generator.outlet`` and
``self.finder.newPrime`` select a port on component, and so very comparable with the `Part selection`_ as described
above.

.. hint:: This use is sometime called a *QualifiedName*, or simple: a *QualID**

.. warning:: Below, we will see the are more selectors then the ‘dot’. As far as we can foresee now, those *QualIDs* can
             only use the dot.

Supplementary cases
*******************

Most programming languages have multiple long-name-like part-selectors; except for the dottedName. For example, ``a[2]`` (the *index
notation*) is conceptually another way to describe ``a.2``. Some languages even support that “dot syntax” for
indexing.
|BR|
Likely, there are many ways name an imported package.

As the Castle syntax isn't completely stable, we like to be flexible, with to option to update/extent the AIGR but not
change it structurally, we look now to “all” possible cases. The AIGR will not support all those options now, but the
current decision shouldn't block future needs.
|BR|
So, let us list “all” extra cases, as used in a great set of languages.


Other Part selectors
--------------------

Common
~~~~~~

Most languages have an **index operator** (``[...]``); Python has even the more generic *slice* (``[`` ... ``:``
... ``:`` ... ``]``)


The call operator (``()``) can also be seen as a selector, especially when it returns a part. For example, ``a.b`` and
``a.__getattribute__(‘b’)`` does (in Python) exactly the same.
|BR|
Even in C++ this is possible (despite more restricted). The infix notation ``a->b`` can be replaced by
``a.operator->())->b``.

In C, we have the ``*`` (dereference),  ``&`` (address-of) and ``->`` (“pointer”) syntax constructions,. In C++,  they
have become real (overridable) operators in C++.  C++ also have added the pointer-variants as ``.*`` and ``->*``
(basically, adding a field offset into the type).
|BR|
Notice, that ``.`` isn't overridable in C++.

Special
~~~~~~~

Some languages support the *pipe* ``|>`` (typically in functional languages, soon also in JavaScript).
|BR|
As a nested function-call, like ``qaz(foo(...))`` is hard to read, we can rewrite that to:
``foo(...) |> qaz()``. As the name suggest, it works alike the Unix-pipe: passing data.

Another modern operator is the *cascade*: ``..``. In Dart (and Smalltalk) it is used to perform a sequence of actions on
the same object without repeating the name.
|BR|
A line as ``foo.something(); foo.qaz(); foo.more()`` then becomes ``foo.something()..qaz()..more()``

Import
~~~~~~

There are also many variants of the *import* statement.
|BR|
There are many alternative keywords in use; instead of *import* terms as *include* and *use* are common. That however
is out of scope; here we focus on the argument: the name of what to import

Most programmers use the mental “dir/sub-dir/file” model for that name.
|BR|
With is fine, even-dough most languages have a lot more options. And even in good-old-C, the ‘``/``’ in that string
isn't the *dir/file* separator --- for example Dos/Windows uses the other slash (‘\\’). Still, any C-developer should
use “``/``”!
|BR|
This path-alike notation is used in most languages. Where the separator can be a slash, a dot, or a even a ``::`` (as in Rust)
--- resembling a common NameSpace notation. Sometimes that *path-notation* is very close to the file-system-path (even allowing grouping
and globing); but usually it more abstract. (like in Python, we you can‘t specify a specific file, but can specify parts
of a file).

Despite that there are many variants, it always a “just a string” (sometimes even the quotes are required)!
|BR|
Usually some characters in that string are not allowed (like space, semi-colon), of have a special meaning (like the
dot, etc). In some languages, that “path alike” string can even be an URL ...

In all cases, that import-name is **not** an identifier, nor should the first part be an (known) identifier.

.. note::

   In some languages, the name (or part of the name) *becomes* an identifier after importing. In Python, for example
   ``from castle import aigr`` will load that (sub)package, put everything in a `module` structure and binds the name
   `aigr` to it Ans thus `aigr` becomes an ID, known in the NameSpace; and a dottedName as ``aigr.AIGRNode`` exist.

.. warning::

   C (and C++) don’t have a real import at all. A line as ``#include <dir/file.h>`` is totally different.
   |BR|
   The compiler never sees it. It is handled by the pre-processor, which simply copies the whole text of the included
   file into the source file. Later, that expanded code given to the C-compiler and parsed.
   |BR|
   This just as a reference, and to show we didn't forget C.


Challenges
**********

The challenge is simple: how to store any dottedName and other “selectors” in the AIGR; in such a way we can extent the
AIGR with other, new name-operators.

Decision Drivers
----------------

1. The Castle-syntax is in development; currently the focus has been on new “CC” (Concurrency, Connections, Components
   *& more*) aspects. But it will become a full language. And as CCastle ambition is ‘the best language ever’, the AIGR will
   potentially support all options all other languages have.
   |BR|
   This simply imply the AIGR should be *“Open for extension, but closed for modification”* (the *S* in SOLID).

#. Another driver is ‘time’.
   |BR|
   Soon, I like to be able to fully compile some variants of ``HelloWorld.Castle``; very minimal (e.g. *It may crash on a
   syntax error:-)*, but working.  This imply, only a minimal part of the new design (of this part of the AIGR) will be
   implemented. And so, the design will be minimal.

   .. _ADR0003-DD3:

#. Last, the AIGR is the common factor in the “:ref:`pipeline architecture <AR_pipeline>`”. All :ref:`Transformers`
   receive an AIGR, to rewrite and optimize it, and post it to the next step.
   |BR|
   So, it is important (or at least *convenient*) that the selected option makes transforming the AIGR is simple.


.. note::

  An early attempt to unify attributes and indexes was described as `Parts` -- which is currently available, but never
  well designed.
  |BR|
  This ADR will either design the Parts, or replace it.


Considered Options
==================

As most languages have “long-names”, all those compilers need to store those --- in the ATS (or similar structures).
|BR|
There are many variants, but mostly in the details. By example, because the implementation-language offers different
options. Below, we study & show the structures; abstracting from the implementation & language details.

Only after studying common structures (there are only 3), and selection one, we will describe the details of the
selected options.


Existing, popular structures
****************************

When we study popular, modern languages, we will see the are only 3 (main) structures used to store long-name in the
various compilers: **Tree**, **Chain**, and “**ParsedText**” (more on that below). And we will see that many compilers
use another structure for part-selection and for imports.


Hierarchical, recursive *Tree*
-------------------------------

Almost all languages parse the dottedNames ``a.b.c`` into the same AST structure: a recursive hierarchical “tree” (actually, a
left-recursive *single child ‘spine’*).
|BR|
Also, the index-operator, the “call-operator”, and a mix of them result in the same structure.

Despite that the technical details differ, the structure is the same:  An recursive tree, where initial ID (‘a’) is at
the bottom, and there is only one child at every level.
|BR|
Below are some diagrams shown for 5 languages and 3 long-names. More details can easily found with AI tools -- non of
those tools could find a relevant AST that used another structure.


.. include:: details0003-longName-Tree.irst

.. important::

   This read as a convincing argument to use the ‘Tree’ in the AIGR too. But remember, the AIGR has another --wider--
   goal than the traditional AST. An AST is often driven by the parser. Common compiler use another format (IM/IR) later
   in the pipeline.

   Especially :ref:`decision driver #3 <ADR0003-DD3>` may not be satisfied.


Linear *Chain* of selectors
----------------------------

The Chain is a linear list (or vector) of ‘Selectors’, in the same order of the code-text. When compared to the *Trees* above, it
holds the same info. That is possible because those Trees above are limited: at every level there is one element. Besides, the
original text is also linear.
|BR|
Moreover, every element in list can have children, whenever it should be possible.

Albeit the Chain isn't used as much in the parse- and abstract- syntax-tree(s), it is used frequently in compilers. For
example for the import (/use/...) statements.

Still, it also used for long-names.
|BR|
Despite that Rust uses a Tree representation in it’s ‘AST’, the rust-compiler has many AST-alike internal
representations.Unlike the Castle’s AIGR, the are all distinct. In short: Code->AST->HIT->THIR->MIR->LLVM-IR. In the
‘MIR’, the Chain-structure is used (then called Place & Projection).

The famous ‘Rust Borrow Checker’ (a kind of mandatory build-in super-linter that enforces memory safety) uses this Chain
representation. Apparently, this form is most convenient to apply all kind of checks

.. include:: details0003-longName-Chain.irst


Parsed Text
-----------

*ParsedText* is just text; but the parser will limit the options. For example, the Python-AST stores the string-name of
the package, but only after validating the name is correct; it will not accept the “::” separator that Rust uses.
|BR|
C++20 does almost the same with the new import statement (again: `#import` is fundamentally different).

This variant is the most limited option, as there is no structure anymore in the AST. For importing that is fine, as the
import engine will handle it anyhow.

.. include:: details0003-longName-ParsedText.irst

Short overview
--------------

The ‘Tree’ and ‘Chain’ store the same information, what is split in the same chunks. Only the *shape* differs. The Chain
is (visually) horizontal, where the Tree is vertical; a bigger distinction is the order. The Chain contains the parts in
the same order as code-text, whereas it is kind of reversed in the Tree.
|BR|
In general, a tree can carry more structure; it can have multiple children in every node. But for long-names that is not
relevant, as the code is linear.

The ParsedText format is really differed. The only advantage is that it’s simple and does need (additional) “Part
Types”.
|BR|
Depending on the import-engine, this may be a (small) pro for the import names. Especially when their is a need to
support extraordinary imports -- like over the internet (like JavaScript: ``import noway from
'https://Albert.Mietus.nl'``




.. hint::

   * Conceptually, it should be possible to transform such a  “spine” Tree into a Chain, and reverse (without losing
     information)
   * A Chain in the AIGR, can be seen as a very shallow, wide tree: as we depict the element below the node itself
   * Remember, also the Chain can carry AIGR-Nodes, and will be part of the AIGR itself

   So, the Chain and the Tree, are (for long-names) almost identical. 

Options for the AIGR
********************



----------------------------------------------------------   


.. rubric:: (OLD) Similar, but different


string, not an chain of attributes. The Rust syntax differs, it uses ``::``: not ``.`` for roughly the same: “``use
std::collections::HashMap;``”. But the meaning is the same, and again is not an ID. Rust parsed the string and break
them up in `PathSegment`’s.  

Many more languages use a similar approach. The dot is frequently used in the text representation, but it’s not
ID-alike, as above.
|BR|
*C#* use the dot-notation in both, and parses it to a  `MemberAccessExpression` or an `QualifiedName`
|BR|
Java is a bit of an exception: the dotted-code is in both cases parsed into a `MemberSelectTree`


Again, this is currently not designed in CCastle; although is sometimes described. Then it is handled a (real)
dotted-name “path”, or simply handled as one sting/ID. Some example code or (handcrafted) AIGR use that as id it is a
valid ID. The various pipeline parts may/will deal with this in various ways.









Outcome
=======

See :need:`ADR_0002` (above) for main resolution.

Consequences
************

-------



..  LocalWords:  CastleCode overridable dottedName dottedNames ADR dereference Smalltalk NameSpace  AST ASTs ParsedText
..  LocalWords:  linter
