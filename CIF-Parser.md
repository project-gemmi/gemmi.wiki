# Gemmi CIF Parser

The parser supports CIF 1.1 spec and some extras.

Currently, it is available as:

* C++11 header-only library, and
* Python (2 and 3) module.

We use it to read:

* mmCIF files
* Chemical Component Dictionary from PDB
* DDL1 and DDL2 dictionaries from IUCr and PDB
* monomer library a.k.a. Refmac dictionary
* a subset of COD

The parser handles:

* all constructs of CIF 1.1 (including *save frames*),
* the `global_` and `stop_` keywords from STAR -- needed for Refmac
  monomer library and `mmcif_nmr-star.dic`, respectively.

It could be extended to handle also the new features of CIF 2.0
or even the full STAR format, but we don't have a good reason to do this.
The same goes for DDLm/dREL.

Additionally:

* names and lines can have any length like in STAR
  (the CIF imposes the limit of 2048 characters, but some mmCIF files
  from PDB exceed it -- 3j3q.cif has two lines >4000),
* unquoted strings cannot start with keywords (STAR spec is ambiguous
  about this -- see
  [StarTools doc](http://www.globalphasing.com/startools/) for details)

Not supported (yet):

* the line wrapping convention (EOL;\EOL)

* Greek letters (`\m` -> µ), accented letters (`\'o` -> ó),
  special alphabetic characters (`\%A` -> Å) and some other codes
  (`\\infty` -> ∞) as per CIF 1.1 markup conventions

CIF parsers in the small-molecules field often face incorrect syntax.
The papers about [iotbx.cif](https://doi.org/10.1107/S0021889811041161)
and [COD::CIF::Parser](http://dx.doi.org/10.1107/S1600576715022396)
enumerate 12 and 10 common error categories, respectively.

As the MX community embraced the CIF format later, the problem may be less
severe for us. So we start with relatively strict parser and will be
pragmatically relaxing it when needed.


## How to use it from C++

The CIF parser is implemented in header files (`#include <gemmi/cif.hh>`),
so you do not need to compile Gemmi.
It has a single dependency: PEGTL (also header-only).
All you need is to make sure that Gemmi and PEGTL headers are in your
project's include path, and compile your program as C++11 or later.

If you'd like Gemmi to uncompress gzipped (.cif.gz) files on the fly,
add `#include <gemmi/cifgz.hh>` and link your program with the zlib library.

The CIF parsing functionality can be used in two ways that roughly
correspond to DOM and SAX parsing:

1. Parse a file (or C++ stream or string) into a document
   that can be easily accessed and manipulated.

2. Define own [PEGTL Actions](https://github.com/taocpp/PEGTL/blob/master/doc/Actions-and-States.md)
   corresponding to the grammar rules from `cif.hh`.
   These actions will be triggered while reading a CIF file.

This documention focuses on the former (DOM parsing).
The hierarchy in the DOM reflects the structure of CIF 1.1:

* Document contains blocks.
* Block contains name-value pairs, loops and frames.
* Frame is like a block, except that it cannot be nested
  (it contains only name-value pairs and loops).
* Loop (*m*×*n* table) contains *n* column names and *m*×*n* values.
* Names are also called *tags*.
* We also keep track of comments, but they are in a separate list.

Example (lists weights of chemical components from mmCIF):

    #include <iostream>
    #include <gemmi/cif.hh>

    int main() {
      gemmi::cif::Document doc("1mru.cif");
      for (const gemmi::cif::Block& block : doc.blocks)
        for (const auto& cc : block.find_loop_values("_chem_comp.", {"id", "formula_weight"}))
          std::cout << cc.as_str(0) << " weights " << cc.as_num(1) << std::endl;
    }

The API is yet to be properly documented.

## How to use it from Python

Python bindings use [pybind11](https://github.com/pybind/pybind11).

Example (says hello to each element found in mmCIF):

    import sys
    from gemmi import cif

    greeted = set()
    if len(sys.argv) != 2: sys.exit(1)
    try:
      doc = cif.Document(sys.argv[1])
      block = doc.sole_block() # mmCIF has exactly one block
      for s in block.find_loop("_atom_site.type_symbol"):
        if s not in greeted:
          print("Hello " + s)
          greeted.add(s)
    except Exception as e:
      print("Oops. %s" % e)
      sys.exit(1)



TODO: pip install gemmi

TODO: documentation


## Utilities

This part of the Gemmi library is accompanied by two utilities:

* A validator that checks the syntax and, optionally, also ontology
  using a corresponding DDL1/DDL2 dictionary,

* a CIF-to-JSON converter -- useful for testing the parser.
  Similar converters are included in cod-tools and in JMol.

## Performance

We owe the good performance to the excellent [PEGTL](https://github.com/taocpp/PEGTL/) project.

In my testing (with GCC 5 and Clang 3.8) Gemmi CIF parser is
3x faster than cif_api (`validate -f` vs `cif2_syncheck -f`),
which in turn [is reported](https://doi.org/10.1107/S1600576715021883)
to be several times faster than iotbx.cif (ucif).

On the other hand the ChimeraX readcif library
(which is not publicly available?) is likely faster than Gemmi.
[This benchmark](http://www.cgl.ucsf.edu/chimerax/docs/devel/core/atomic/readcif_cpp/docs/compare.html)
reports that readcif run in the "tokenized" mode reads
3j3q.cif (250MB) in 1.8 sec (20x faster than cifparse-obj and ucif).
On my computer (with similar spec) Gemmi parses the same file in <2s in the validation-only mode,
but in >4s when copying all the strings into a DOM structure.
Doing the same what that benchmark does should be somewhere between 2 and 4s.
It's not a rigorous comparison but readcif seems to be faster.

Final notes:
* while it may be surprising that the differences between programs are more than 10x,
  it is the same with [JSON parsers](https://github.com/miloyip/nativejson-benchmark),
* and it hardly ever matters.

## Design rationale

### Parser

Parsing formal languages is a well-researched topic in computer science.
The first versions of lex and yacc - popular tools that generate lexical
analyzers and parsers - were written in 1970's. Today many tools exist
to translate grammar rules into C/C++ code.
On the other hand many compilers and high-profile tools use hand-coded
parsers - as it is more flexible.

Looking at other STAR and CIF parsers -- some use parser generators
(COD::CIF::Parser and starlib2 use yacc/bison, iotbx.cif uses Antlr3),
others are hand-coded.

I had experience with flex/bison and Boost.Spirit
(and I wanted to try also Lemon and re2c for some time)
but I picked PEGTL for this task. I was convinced by the TAOC++ JSON
parser that a good balance of simplicity and performance.

PEGTL is a C++ library (not a generator) for creating PEG parsers.
PEG stands for Parsing Expression Grammar -- a simpler approach than
tradional Context Free Grammar.

As a result, our parser depends on a third-party (header-only) library,
but the parser itself is pretty simple.

### Data structures

The next thing is how we store the data read from file.
We decided rely on the C++ standard library where we can.

Generally, storage of such data involves (in C++ terms) some containers
and a union/variant type for storing values of mixed types.

We use primarily `std::vector` as a container,
and `std::unordered_map` when quicker access is needed.

Custom structures with (unrestricted) unions are used where variants
are needed.

Strings are stored in `std::string` and it is fast enough.
Mainstream C++ standard libraries have short string optimization (SSO)
for up to 15 or 22 characters, which covers most of the values in mmCIF files.

Other files that we plan to use are much smaller than large mmCIF files.
For example, the biggest dictionary (PDBx/mmCIF) is only 3.7MB and is parsed
and indexed in less than 50ms. So we do not need to optimize for it.

Many CIF readers do not store comments, as they are not part of the data.
In our case we may want to read, manipulate and save mmCIF file preserving
as much of the original file as possible. So we record the order of items,
comments and line breaks (but for now not any other whitespaces).
