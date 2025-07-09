<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
This `github` project defines a formal and informal language specification for
Bali Document Notation™ (aka Bali).  Bali can be used to capture information
about just about anything in a structured way.  It has constructs that allow the
capture of structural information as well as procedural information.  It is also
high-level enough to be useful to programmers and non-programmers alike.

From a non-programming perspective, this wiki provides a detailed [language
specification](Language-Specification) with examples Bali documents.

From a programming perspective, this project provides the normal tools needed
when working with a
[formal language syntax specification](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn):
 * parser
 * formatter
 * abstract syntax trees
 * visitor pattern

The following diagram demonstrates how the key components of this project
interact to parse, validate and format a document captured in a `*.bali` file:

![Document Reformatting](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/DocumentReformatting.jpg)

### Getting Started
Once you have defined a document in a `Document.bali` file, this project can be
used to parse, validate and reformat it.

Start with the following code to get going:
```go
import (
    uti "github.com/craterdog/go-missing-utilities/v7"
    doc "github.com/bali-nebula/go-document-notation/v3"
)

// Read in the language syntax.
var filename = "./Document.bali"
var source = uti.ReadFile(filename)

// Parse the document into its abstract syntax tree (AST).
var document = not.ParseSource(source)

// Validate the document.
not.ValidateDocument(document)

// Format the document.
source = not.FormatDocument(document)

// Write back out the canonically formatted document.
uti.WriteFile(filename, source)
```

To view examples of documents defined using Bali Document Notation™ click on
the links listed in the side bar in the upper right corner [↗️](Home) of this
page.

### Under the Covers
The package structure for this `github` project is as follows:

![Package Structure](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/PackageModel.jpg)

The class model for the `grammar` package is:

![Grammar Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/GrammarClassModel.jpg)

And the default constructors and global functions for the `module` package are:

![Module Package](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/ModuleClassModel.jpg)

