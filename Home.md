[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
This `github` project defines a formal and informal language specification for
Bali Document Notation™ (aka Bali).  Bali can be used to capture information
about just about anything in a structured way.  It has constructs that allow the
capture of structural information as well as procedural information.  It is also
high-level enough to be useful to programmers and non-programmers alike.

From an informal perspective, this wiki provides a detailed [language
specification](Language-Specification) with examples of Bali documents.

From a programming perspective, this project provides the tools needed when
working with a
[formal language syntax](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn):
 * abstract syntax trees
 * visitor pattern
 * parser
 * formatter

The following diagram demonstrates how the key components of this project
interact to parse, validate and format a document captured in a `*.bali` file:

![Document Reformatting](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/DocumentReformatting.jpg)

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/PackageModel.jpg)

The class model for the `grammar` package is:

![Grammar Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/GrammarClassModel.jpg)

And the default constructors and global functions for the `module` package are:

![Module Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/ModuleClassModel.jpg)

