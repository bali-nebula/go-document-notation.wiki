[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

## Overview
Bali Document Notation™ (Bali) can be used to capture information about just
about anything in a consistent, predictable way.  It has constructs that allow
the capture of structural information as well as procedural information.  It is
also high-level enough to be useful to both programmers and non-programmers
alike.

### Contents
This language specification is organized top-down starting with the definition
of a document and working through the different component types that are used
to make up a document.  Each section provides a formal definition of the syntax
rules for each component type as well as an informal description of the
component type along with some simple examples.
 * [Documents](#documents)
 * [Elements](#elements)
 * [Sequences](#sequences)
 * [Ranges](#ranges)
 * [Collections](#collections)
 * [Procedures](#procedures)
 * [Expressions](#expressions)
 * [Example](#example-program)

### Conventions
We assume the following to be true:
 * Carriage returns ("\r") are a waste of space (sorry Microsoft®, but it's
 true).
 * Tabs ("\t") are confusing and have nonstandard widths which complicates
 formatting (sorry Google™, but it's also true).

Neither are allowed as "whitespace" characters in Bali Document Notation™
(Bali).  In fact, the only allowed whitespace characters are the space (" ")
and end-of-line ("\n") characters. It's simple and consistent.

There are only a few notational conventions to be aware of when reading this
document.

All rule definitions and token regular expressions for the language grammar will
be shown using Crater Dog Syntax Notation™ (CDSN) in quoted blocks with a
vertical line to the left of it like this:
>     $Document: comment? Component
>     
>     $Component: Literal Parameters? note?

There are three types of definitions to be aware of:
 * `MixedCase` - References a rule definition.
 * `lowercase` - References a token expression definition.
 * `ALLCAPS` - References an expression fragment definition.

Also, the following expression fragments are intrinsic to CDSN:
 * `ANY` - Represents any unicode character except end-of-line.
 * `CONTROL` - Represents any control character.
 * `DIGIT` - Represents any unicode digit.
 * `EOL` - Represents an end-of-line character.
 * `LOWER` - Represents any unicode lowercase character.
 * `UPPER` - Represents any unicode uppercase character.

For a full description of CDSN click
[here](https://github.com/craterdog/go-syntax-notation/wiki).

All example components are either shown inline like `true`, or as a document
like this:
```
[
    $firstName: "Hercule"
    $lastName: "Poirot"
    $born: <1861-02-25>
    $died: <1946-08-12>  ! Spoiler Alert: It wasn't murder.
](
    $type: /bali/history/detectives/Headstones
)
```

The above example introduces the concept of an annotation. Annotations are
notes or multiline comments that begin with a "!" character, reminiscent of
the ⚠️  symbol to grab your attention.  And speaking of attention grabbing, we
use this same symbol throughout this document to highlight important notes.

## Documents
Bali is a document-based language. A document is primarily made up of a
component and any subcomponents it contains.
>     $Document: comment? Component
>     
>     $Component: Literal Parameters? note?
>     
>     $Literal:
>         Element
>         Sequence
>         Range
>         Collection
>         Procedure
>     
>     $Parameters: "(" Constraint+ ")"
>     
>     $Constraint: symbol ":" Component

A document consists of an optional comment heading followed by a component.  A
component is made up of a—potentially parameterized—literal value and an
optional note.

### Parameters
Parameters define constraints on the literal value.  In other programming
languages this is often referred to as "parameterized types" or "generics".

⚠️  Notice that a sequence of parameters requires at least one constraint to be
defined.  Notice that since constraints contain components they may also be
parameterized.

The following simple examples show parameterized elements:
```
<1962-04-25T06:31>(
    $timezone: "Mountain Standard Time"
)

[
    $alpha
    $beta
    $gamma
](
    $type: /bali/types/collections/Set(
        $valueType: /bali/types/sequences/Symbol
    )
)
```

The first example consists of a moment in time—parameterized by a timezone.

⚠️  The "key" part of a parameter must be a symbol—symbols begin with a "$".
The "value" part may be any type of component but in this case it is a quote.

The second example shows a set collection containing three symbols.  The order
of the symbols is automatically maintained by the set—in this case
alphabetically.

A single component may be contained within a document with an optional comment
heading.  Once a document has been created it can then be formatted in a
canonical way.

![Lifecycle](https://raw.githubusercontent.com/wiki/bali-nebula/go-document-notation/docs/images/Lifecycle.jpg)

Documents can be parsed into their corresponding abstract syntax tree (AST) and
reformatted again with no loss of information (including any annotations) in the
round-trip lifecycle.

⚠️  A document may contain any UTF-8 encoded character including emojis.

Here are several more examples of documents with and without parameters and
comment headings:
```
"Derk Norton"

!> An automatic withdrawal. <!
12.95(
    $currency: $USD
)

!>
    Unix time is currently defined as the number of non-leap seconds which have
    passed since 00:00:00 UTC on Thursday, 1 January 1970, which is referred to
    as the Unix epoch.
      —https://en.wikipedia.org/wiki/Unix_time
<!
<1970-01-01T00:00:00.000>(
    $country: "England"
    $city: "London"
    $borough: "Greenwich"
)

!> The range of ordinal numbers. <!
[1..∞)
```

Each parameter is listed on a separate line.  At least one parameter is required
for a parameterized component.

## Elements
An element is a literal type that is both atomic and immutable.
>     $Element:
>         angle
>         boolean
>         duration
>         glyph
>         moment
>         number
>         percentage
>         probability
>         resource

⚠️  While each element is simply represented as a Go `string` in the abstract
syntax tree (AST), each sequence maps directly to a corresponding element in
the `go-essential-primitives` github project located
[here](https://github.com/craterdog/go-essential-primitives/wiki).

### Angles
An angle element is a token expression representing a mathematical angle
measured in radians.
>     $angle: '~' ('0' | AMPLITUDE)
>     
>     $AMPLITUDE: ('0' FRACTION | ORDINAL FRACTION?) EXPONENT? | TRANSCENDENTAL
>     
>     $FRACTION: '.' BASE10+
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $BASE10: ['0'..'9']
>     
>     $EXPONENT: 'E' SIGN? ORDINAL
>     
>     $SIGN: '+' | '-'
>     
>     $TRANSCENDENTAL: "e" | "pi" | 'π' | "tau" | 'τ' | "phi" | 'φ'

Each angle begins with a "~" character followed by the value zero, or a positive
real magnitude. If the value of the angle is outside the range `[0..τ)` in the
real number range it will automatically be _renormalized_ to be in that range.

⚠️  The constant τ is equal to 2π. If this constant looks foreign (Greek) to
you, refer to the [Tau Manifesto](https://tauday.com/tau-manifesto) for a fun
and thought provoking read.

If you are unfamiliar with range notation (i.e. `[0..τ)`) see the section
on [ranges](#ranges) for a descriptions of what they are and what the round
and square brackets shown in the range mean.

Here are several examples of angles:
```
~π  ! This is equivalent to ~pi

~0.707106781186548

~0

~τ  ! This is equivalent to ~tau
```

The last two examples would have the same magnitude of zero due to the
renormalization process.

### Booleans
A boolean element is a token expression that represents the standard boolean
values `false` and `true`.
>     $boolean: "false" | "true"

### Durations
A duration element is a token expression that represents a duration of time. It
is independent of location and of any particular moment in time.
>     $duration: "~P" (WEEKS | (YEARS? MONTHS? DAYS? ('T' HOURS? MINUTES? SECONDS?)?))
>     
>     $WEEKS: TIMESPAN 'W'
>     
>     $YEARS: TIMESPAN 'Y'
>     
>     $MONTHS: TIMESPAN 'M'
>     
>     $DAYS: TIMESPAN 'D'
>     
>     $HOURS: TIMESPAN 'H'
>     
>     $MINUTES: TIMESPAN 'M'
>     
>     $SECONDS: TIMESPAN 'S'
>     
>     $TIMESPAN: '0' | (ORDINAL FRACTION?)
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $FRACTION: '.' BASE10+
>     
>     $BASE10: ['0'..'9']

Each duration begins with a "~" character followed by either a timespan of weeks,
or a combination of timespans of years, months, days, hours, minutes,
and seconds.

Here are several examples of durations:
```
~P0W  ! No time duration at all.

~P13.0446428W

~P4Y

~P30.4375D

~PT7H15M

~P1Y2M3DT4H5M6S
```

### Glyphs
A glyph element is a token expression that represents a single, printable
unicode character.
>     $glyph: "'" (ESCAPE | ~[CONTROL]) "'"
>     
>     $ESCAPE: '\' (UNICODE | ['a' 'b' 'f' 'n' 'r' 't' 'v' '\'])
>     
>     $UNICODE: ('u' BASE16{4}) | ('U' BASE16{8})
>     
>     $BASE16: BASE10 | ['a'..'f']
>     
>     $BASE10: ['0'..'9']

A quoted string can be viewed as a sequence of glyphs.

Here are several examples of glyphs:
```
'X'

'😊'

'界'

'''  ! The glyph for a single quote.
```
⚠️  Notice that even a single quote can easily be represented as a glyph
without requiring any escape sequences.

### Moments
A moment element on the other hand is a token expression that represents a
particular moment in time with respect to Universal Coordinated Time (UTC). It
can be parameterized to refer to a different timezone by appending the
appropriate parameterized location information.
>     $moment: '<' SIGN? YEAR '-' MONTH '-' DAY ('T' HOUR (':' MINUTE (':' SECOND FRACTION?)?)?)? '>'
>     
>     $SIGN: '+' | '-'
>     
>     $YEAR: '0' | ORDINAL
>     
>     $MONTH: ('0' ['1'..'9']) | ('1' ['0'..'2'])
>     
>     $DAY: ('0' ['1'..'9']) | (['1'..'2'] ['0'..'9']) | ('3' ['0'..'1'])
>     
>     $HOUR: (['0'..'1'] ['0'..'9']) | ('2' ['0'..'3'])
>     
>     $MINUTE: ['0'..'5'] ['0'..'9']
>     
>     $SECOND: (['0'..'5'] ['0'..'9']) | ('6' ['0'..'1'])  ! Handles leap-seconds.
>     
>     $FRACTION: '.' BASE10+
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $BASE10: ['0'..'9']

Each moment in time is delimited by angle brackets. A moment must have a year
followed by optional month, day, hour, minute, second and fraction of a second.

⚠️  A moment can be negative to denote a moment before the common era (BCE).

Here are a few examples of moments:
```
<2009-04-01>

<1776-07-04T09:30>

<-1-02-03T04:05:06.789>
```

### Numbers
A number element is a token expression that represents a complex number mapped
to the [Riemann sphere](https://en.wikipedia.org/wiki/Riemann_sphere) which has
a single zero value at the south pole and a single infinite value at the
north pole. The values `1`, `i`, `-1`, and `-i` are arranged evenly
counter-clockwise (looking downward) around the equator of the sphere. All
other numbers map somewhere onto the surface of the sphere.
>     
>     $number: POLAR | RECTANGULAR | IMAGINARY | REAL
>     
>     $POLAR: AMPLITUDE "e^~" AMPLITUDE 'i'
>     
>     $RECTANGULAR: SIGN? AMPLITUDE SIGN AMPLITUDE 'i'
>     
>     $IMAGINARY: FLOAT 'i'
>     
>     $REAL: FLOAT | '0' | INFINITY | UNDEFINED
>     
>     $FLOAT: SIGN? AMPLITUDE
>     
>     $SIGN: '+' | '-'
>     
>     $AMPLITUDE: ('0' FRACTION | ORDINAL FRACTION?) EXPONENT? | TRANSCENDENTAL
>     
>     $FRACTION: '.' BASE10+
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $BASE10: ['0'..'9']
>     
>     $TRANSCENDENTAL: "e" | "pi" | 'π' | "tau" | 'τ' | "phi" | 'φ'
>     
>     $EXPONENT: 'E' SIGN? ORDINAL
>     
>     $INFINITY: SIGN? ("infinity" | '∞')
>     
>     $UNDEFINED: "undefined"

A number that has no real part or has no imaginary part is represented as
a pure imaginary number or a pure real number respectively. Zero and infinity
each have their own representation.

A complex number in rectangular form consists of a real floating point value
and an imaginary floating point value. A complex number in polar form consists
of a positive real magnitude and an imaginary angle in the range `[~0..~τ)`.

⚠️  Using the Riemann sphere makes our number system just about as mathematically
complete as is known to be possible. The mapping removes many of the
idiosyncrasies associated with the "normal" complex plane. This simplifies most
of the mathematical operations involving zero and infinity:
```
z + 0 = z
z + ∞ = ∞

z - ∞ = ∞  ! z ≠ ∞
∞ - z = ∞  ! z ≠ ∞

z * 0 = 0  ! z ≠ ∞
z * ∞ = ∞  ! z ≠ 0

0 / z = 0  ! z ≠ 0
z / 0 = ∞  ! z ≠ 0

z / ∞ = 0  ! z ≠ ∞
∞ / z = ∞  ! z ≠ ∞

z ^ 0 = 1  ! z ≠ 0
0 ^ z = 0  ! z ≠ 0

z ^ ∞ = ∞  ! z ≠ 0
∞ ^ z = ∞  ! z ≠ 0
```

And only leaves the following operations as `undefined`:
```
∞ - ∞ = undefined
0 * ∞ = undefined
0 / 0 = undefined
∞ / ∞ = undefined
0 ^ 0 = undefined
∞ ^ 0 = undefined
```

The resulting number system is easier to use for most applications. For
numerical analysis the ANSI plus and minus zero values are often used as a
crutch that leads to misleading convergence information for oscillating
functions. In the case of numerical analysis it is probably better to track
the course of the function as it converges than to look at the final value.

Here are some examples of numbers:
```
undefined

0

1.23

6.62607015E-34  ! The Planck constant.

e

π

i

πi

-i

-τi

∞

infinity

1-1i

-3+4i  ! An example of rectangular form.

1.23E45e^~πi  ! An example of polar form.
```

⚠️  One final note, even though the values `-∞` and `+∞` have no meaning on the
Riemann Sphere they do have meaning on the real number line. For example, the
numbers in the range `(-∞..+∞)` include all real numbers (see the section on
[ranges](#range) for a better understanding of this concept).

### Percentages
A percentage element is a token expression that represents the normal meaning of
a percentage using the standard notation.
>     $percentage: REAL '%'
>     
>     $REAL: FLOAT | '0' | INFINITY | UNDEFINED
>     
>     $FLOAT: SIGN? AMPLITUDE
>     
>     $SIGN: '+' | '-'
>     
>     $AMPLITUDE: ('0' FRACTION | ORDINAL FRACTION?) EXPONENT? | TRANSCENDENTAL
>     
>     $FRACTION: '.' BASE10+
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $BASE10: ['0'..'9']
>     
>     $TRANSCENDENTAL: "e" | "pi" | 'π' | "tau" | 'τ' | "phi" | 'φ'
>     
>     $EXPONENT: 'E' SIGN? ORDINAL
>     
>     $INFINITY: SIGN? ("infinity" | '∞')
>     
>     $UNDEFINED: "undefined"

Each percentage is a real value followed by the percent sign. The actual value
of the percent is that real number divided by 100.

Here are a few examples of percentages:
```
-5%

0%

23.5%

100%

123.4%
```

### Probabilities
A probability element is a token expression that represents the standard
mathematical meaning of a probability in the range `[0..1]` of real numbers
(again, see the section on [ranges](#range) if this notation is new to you).
>     $probability: 'p' ('0' FRACTION? | "1")
>     
>     $FRACTION: '.' BASE10+
>     
>     $BASE10: ['0'..'9']

A few example probabilities this distinction more clear:
```
p0      ! Will never occur.

p0.001  ! Is unlikely to occur.

p0.5    ! Has an even chance of occurring.

p1      ! Will always occur.
```

### Resources
A resource element is a token expression that represents a _uniform resource
identifier_ or [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier)
and is used to refer to and access anything on the web.
>     $resource: '<' SCHEME ':' ("//" AUTHORITY)? '/' PATH ('?' QUERY)? ('#' FRAGMENT)? '>'
>     
>     $SCHEME: ALPHA (ALPHANUMERIC | '+' | '-' | '.')*
>     
>     $AUTHORITY: ~['/' CONTROL]+
>     
>     $PATH: ~['?' '#' '>' CONTROL]*
>     
>     $QUERY: ~['#' '>' CONTROL]*
>     
>     $FRAGMENT: ~['>' CONTROL]*
>     
>     $ALPHANUMERIC: ALPHA | BASE10
>     
>     $ALPHA: ['A'..'Z' 'a'..'z']
>     
>     $BASE10: ['0'..'9']

⚠️  The different parts of a resource have the standard syntax and meaning. The
only thing special about the Bali Document Notation™ (Bali) for a URI is that
each resource is enclosed in angle brackets.

Here are a few examples of resources:
```
<https://google.com>

<https://github.com/bali-nebula/go-document-notation/wiki/Language-Specification#Resources>

<mailto:craterdog@gmail.com>

<nebula:/BDBK83JS4YDAZJKAT9D646Z3PAXY4SXJ:v1?SHA512=sA0XXuqmJesroK5py29GyuovYP2Zv9BoemeVFc2_rB9QNyBNrAIh23gCTYSh8kAidILEBOyPSW5bUOnZW-mMrQ>
```

## Sequences
A sequence is a literal string type that is immutable and is made up of
more basic values that may be iterated over.
>     Sequence:
>         binary
>         bytecode
>         name
>         narrative
>         pattern
>         quote
>         symbol
>         tag
>         version

⚠️  As with elements, each sequence is represented as a Go `string` in the
abstract syntax tree (AST).  However, each sequence maps directly to a
corresponding sequence in the `go-essential-primitives` github project located
[here](https://github.com/craterdog/go-essential-primitives/wiki).

### Binaries
A binary string is a token expression that represents a sequence of bytes that
has been encoded using base 64 encoding.
>     $binary: "'>" (EOL (SPACE* BASE64{2..60} EOL)+ SPACE*)? "<'"
>     
>     $BASE64: ALPHANUMERIC | ['+' '/']
>     
>     $ALPHANUMERIC: ALPHA | BASE10
>     
>     $ALPHA: ['A'..'Z' 'a'..'z']
>     
>     $BASE10: ['0'..'9']

The binary string type spans multiple lines and is formatted to 60 character
indented blocks, each on their own line.  We include—as part of the
delimiters—angle brackets that point in the direction of the multiline binary
string. This makes it easy to see the beginning and ending of the binary string.

Here are several examples of binary sequences:
```
'><'  ! An empty binary string (like the contents of an empty file).

'>
    NyiXwRMG7OzG8P8y21A6lTFKWU6sFel5vCaYw1kslyq0gLkJTMHu5iNaFRwZ
<'

'>
    EEzlwvUOVeuvUfs/IbPxLTZQqSFuy50r/XLCHdtnkB/fdwTzcwd3ManlLh+G
    WnQ4dN6fednRMep1pKYUVsEXaTz63jIwM62ID0hCukrP3CRiHZwYIgKnQ00w
    Rrk30KChDM1NILvA675+T6yR7P3xg/d8v/Rd35WPe4fZ5ACLzf6J7+ZTGDws
    SZX92PsBv+4fiMG4dLUMxjnNVvN9LElT9nVy7BAB9i5PiBOr2hFuV8+FTTBy
    oE89y7SjSM7BLw7m6DEfYJf5sapuz05pythmmqcqbbU9eDWkEfLbaS5MxYdN
    JocIaQNamhzDhmriK0WEWNdUdzRC992R2ZkTYAQ8vg
<'  ! This is a multiline binary string with 60 characters (45 bytes) per line.
```

### Bytecodes
A bytecode string is a token expression that represents a sequence of 16 bit
assembly instructions that have been encoded using base 16 (hexadecimal)
encoding.
>     $bytecode: "'>" EOL (SPACE* INSTRUCTION{1..12} EOL)+ SPACE* "<'"
>     
>     $INSTRUCTION: ':' BASE16{4}
>     
>     $BASE16: BASE10 | ['a'..'f']
>     
>     $BASE10: ['0'..'9']

The bytecode string type spans multiple lines and is formatted to 12 instruction
indented blocks per line.  Unlike binary sequences, bytecode sequences cannot be
empty.  They must contain at least one instruction.  Each instruction begins
with a colon.

Here a few examples of bytecode sequences:
```
'>
    :0000
<'

'>
    :a1b2:c3d4:e5f6
<'

'>
    :0053:11d7:22ce:0458:0522:05ec:0c34:1661:04a0:26e2:1c53:0085
    :22b8:13b3
<'  ! This is a multiline bytecode string with 12 instructions per line.
```

### Names
A name string is a token expression that represents a sequence of folders
in a hierarchical name space.
>     $name: ('/' FOLDER)+
>     
>     $FOLDER: ALPHANUMERIC (('-' | '.')? ALPHANUMERIC)+
>     
>     $ALPHANUMERIC: ALPHA | BASE10
>     
>     $ALPHA: ['A'..'Z' 'a'..'z']
>     
>     $BASE10: ['0'..'9']

The folders in a name are separated by a "/" character.

Here are a few examples of name sequences:
```
/bali

/types/sequences/Name/v1.2.3

/acme/products/end-of-life/WizBang1000
```

### Narratives
A narrative string is a token expression that represents a sequence of unicode
characters spanning multiple indented lines. It is useful for capturing a text
narrative without having to escape special characters like quotes and
end-of-line (i.e. EOL) markers.
>     $narrative: "\">" EOL (ANY | EOL)+ EOL SPACE* "<\""

⚠️  As with the other multiline string types we include as part of the delimiters
angle brackets that point in the direction of the multiline narrative string.
This makes it easy to distinguish between a single line quote and a multiline
narrative string.

Here is a simple example of a narrative string:
```
">
    Cascading Water
    Shimmering in the Moonlight
    Sweet Serenity
        - A Haiku by Derk Norton
<"
```

The content of each narrative string is indented to make it easier to spot
between the delimiters.

### Patterns
A pattern string is a token expression that represents a
[regular expression](https://github.com/google/re2/wiki/Syntax) that can be
used to match the unicode character string patterns in other elements.
>     $pattern: "none" | REGEX | "any"
>     
>     $REGEX: '"' CHARACTER+ '"' '?'
>     
>     $CHARACTER: ESCAPE | '\' '"' | ~['"' CONTROL]
>     
>     $ESCAPE: '\' (UNICODE | ['a' 'b' 'f' 'n' 'r' 't' 'v' '\'])
>     
>     $UNICODE: ('u' BASE16{4}) | ('U' BASE16{8})
>     
>     $BASE16: BASE10 | ['a'..'f']
>     
>     $BASE10: ['0'..'9']

Each pattern is either a keyword (`none` or `any`) or a quoted string followed
by a question mark. But the text string in the quotes must be a valid regular
expression.

Here are a few examples of patterns:
```
none          ! Matches no text string.

"b[aeiou]t"?  ! Matches "bat", "bet", "bit", "bot", and "but".

any           ! Matches any text string.

```

### Quotes
A quote string is a token expression that represents a single-line sequence of
unicode characters within a pair of double quotes. A quote string is used for
capturing information about things that don't take up more than one line.
>     $quote: '"' CHARACTER* '"'
>     
>     $CHARACTER: ESCAPE | '\' '"' | ~['"' CONTROL]
>     
>     $ESCAPE: '\' (UNICODE | ['a' 'b' 'f' 'n' 'r' 't' 'v' '\'])
>     
>     $UNICODE: ('u' BASE16{4}) | ('U' BASE16{8})
>     
>     $BASE16: BASE10 | ['a'..'f']
>     
>     $BASE10: ['0'..'9']

Here are a few examples of quote sequences:
```
""  ! This is an empty quote.

"To be, or not to be, that is the question..."

"This quote contains an escaped \" character."
```

### Symbols
A symbol string is a token expression that represents the name of a local
value.  The value associated with the symbol may be a variable, attribute,
constraint or even a procedure.
>     $symbol: '$' identifier
>     
>     $identifier: LETTER (LETTER | DIGIT | '-')*
>     
>     $LETTER: LOWER | UPPER

To refer to the value of the symbol rather than the symbol itself, simply use
the identifier part of the symbol without the "$" prefix.

A symbol is specified when a component value is being assigned to it, either
in a `let` clause or in an explicit attribute or constraint declaration. The
identifier for the symbol is then used when accessing the component value
associated with it.

⚠️  Most programming languages don't make the distinction between the name of a
component and the value of the component, but by doing so, Bali allows symbols
to be assigned as the value of other symbols which is very powerful for certain
applications.

Here are a few examples of symbols:
```
$index

$x

$List

$getValue
```

### Tags
A tag string is a token expression that represents a random identifier that is
guaranteed to be unique within a sample space that is much smaller than the
square root of the total number of possible tags of the same size.  A tag string
works well as an opaque key in data stores.
>     $tag: '#' BASE32{13..}
>     
>     $BASE32: BASE10 | ['A'..'D' 'F'..'H' 'J'..'N' 'P'..'T' 'V'..'Z']
>     
>     $BASE10: ['0'..'9']

A minimum of 13 base 32 characters (8 bytes) is required for each tag string.
This ensures that the tag string is self hashing.

⚠️  The characters used for the base 32 encoding eliminate the vowels "E", "I",
"O" and "U" to avoid confusion with zero and one and to help avoid random
(potentially offensive) words occurring in the encoding string.

### Versions
A version string is a token expression that represents a sequence of ordinal
numbers that specify the different version levels for the version string.
>     $version: 'v' ORDINAL ('.' ORDINAL)*
>     
>     $ORDINAL: ['1'..'9'] BASE10*
>     
>     $BASE10: ['0'..'9']

⚠️  Since an ordinal number cannot be zero, none of the version levels can be
zero.  What is the "zeroth" version of something anyway? It causes endless
confusion so we don't support such a thing.

Here are a few examples of version sequences:
```
v1

v1.2

v3.16.5
```

## Ranges
A range is an implicit sequence of primitive values designated by specifying the
first and last values (i.e. the endpoints) in the range.  If the values in a
range are discrete values then the range can be iterated over.
>     $Range: Left Primitive? ".." Primitive? Right
>     
>     $Primitive:
>         Element
>         Sequence

### Primitives
There are three possible types of ranges made up of primitive values:
 * intervals contain a finite number of discrete elements;
 * spectrums contain an infinite number of discrete sequences;
 * and continuums contain an infinite number of continuous elements.

The primitive value endpoints in a range are optional.  If an endpoint is not
specified the range goes indefinitely in that direction.  However, at least one
endpoint value must be specified to determine the type of values in the range.
The endpoints are ordered such that the first value must come before the last
value in their natural ordering.

### Brackets
⚠️  Each range is delimited by square or round brackets.  The type of bracket on
each end of the range determines whether or not that endpoint is included in the
range.
>     $Left:
>         "["
>         "("
>     
>     $Right:
>         "]"
>         ")"

The square and round brackets indicate inclusiveness as follows:
 * `(a..b)` - Neither endpoint is included.
 * `[a..b)` - Only the left endpoint is included.
 * `(a..b]` - Only the right endpoint is included.
 * `[a..b]` - Both endpoints are included.

⚠️  Unlike primitive types like elements and sequences, a range is represented
by a Go class in the abstract syntax tree (AST).  Nevertheless, each range
maps directly to a corresponding range in the `go-essential-composites` github
project located [here](https://github.com/craterdog/go-essential-composites/wiki).

Here are a some examples of ranges:
```
[1..]         ! All ordinal integers.

(..0)         ! All negative real numbers.

['a'..'z']    ! All ASCII lowercase glyphs.

["A".."Fe")   ! The words in a dictionary beginning with "A" and ending before "Fe".

(v1.2..v1.6]  ! A range of valid version numbers.

[~0..~τ)      ! All legal angles where τ has the value 2π.

[0..+∞)       ! All non-negative real numbers.

(-∞..+∞)      ! All real numbers.
```

⚠️  Notice that square brackets may be used for unspecified integer endpoints
since there is a maximum range of integers representable by a computer.  But
unspecified real number endpoints must be round brackets to specify -∞ or +∞.

## Collections
A collection is a composite type that is made up of a mutable sequence of
components that may be iterated over.  This recursive nature of documents is
what gives the Bali language its descriptive power.
>     $Collection:
>         Empty
>         Items
>         Attributes
>     
>     $Empty: "[" ":"? "]"

Collections are delimited by brackets and each component contained in a
collection is listed on a separate line.  An empty collection may be either
an empty collection of items or an empty collection of attributes:
```
[ ]  ! An empty collection of items.

[:]  ! An empty collection of attributes.
```

⚠️  As with ranges, each collection is represented by a Go class in the
abstract syntax tree (AST).  Nevertheless, each collection maps directly to a
corresponding collection in the `go-essential-composites` github
project located [here](https://github.com/craterdog/go-essential-composites/wiki).

### Items
A collection of items is a sequence of components.  As with all collection types
the items can be iterated over.
>     $Items: "[" Component+ "]"

⚠️  Notice that a collection of items requires at least one item to distiguish it
from an empty collection.

Here is an example of items in a collections:
```
[
    $red
    $orange
    $yellow
    $green
    $blue
    $indigo  ! The forgotten color.
    $violet
]  ! A collection of symbols.
```

The examples demonstrate trailing notes on both an individual item and at the
end of collections.

### Attributes
A collection of attributes is a sequence of key-value associations.  Like all
collections the attributes in an attribute collection can be iterated over.
>     $Attributes: "[" Association+ "]"
>     
>     $Association: Primitive ":" Component
>     
>     $Primitive:
>         Element
>         Sequence

An association maintains a binding between an immutable primitive key and a
mutable component.

⚠️  Again, a collection of attributes requires at least one key-value
association to distinguish it from an empty collection.

Here are a few examples of attribute collections:
```
[
    $foo: 1
    $bar: 2
]

[
    "pi": ~π
    "phi": φ  ! The golden mean.
    "e": e
    "ordinals": [1..)
]
```

There are five common types of collections of components:
 * catalogs that maintain a sortable sequence of key-value pair attributes;
 * lists that maintain a sortable sequence of items;
 * sets that maintain an ordered sequence of unique items;
 * stacks that maintain a last-in-first-out (LIFO) sequence of items;
 * and queues that maintain a shared first-in-first-out (FIFO) sequence of items.

⚠️  Similar to the range type, the collection type is represented by a Go class
in the abstract syntax tree (AST).  And again, each collection type maps
directly to a corresponding collection type in the `go-essential-composites` github
project located [here](https://github.com/bali-nebula/go-essential-composites/wiki).

## Procedures
A procedure is a composite type that is made up of a mutable sequence of
executable statements that may be iterated over.
>     $Procedure: "{" Statement* "}"

Here are a few simple examples of procedures:
```
{ }  ! This is an empty procedure.

{
    ! This is an infinite loop.
    while true do {
    }
}
```

⚠️  Notice that a statement may contain nested procedures which is typical of
control related statements.

### Annotations
An annotation is either a trailing note or a possibly multiline comment that
adds free-form context to a document or statement in a procedure.
>     $note: "! " ~[CONTROL]*
>     
>     $comment: "!>" (ANY | EOL)+ SPACE* "<!"  ! Chooses the shortest match.
>     

⚠️  Note that unlike in most programming languages, annotations in the Bali
language are **not** ignored by the parser and are included in the abstract
syntax tree (AST) definition.

Here are a couple more examples of annotations:
```
! This is a note.  It only takes up a single line.

!> This is a singleline comment. <!

!>
    This is a multiline
    comment containing a

    blank line.
<!
```

⚠️  The text for a multiline comment is indented to make it easier to spot
between the two delimiters.

### Statements
Every statement consists of a main clause that defines the primary action to be
performed plus an optional (exception handling) on clause that attempts to
handle any exceptions that are thrown while executing the main clause.
>     $Statement: comment? MainClause OnClause?
>     
>     $OnClause: "on" symbol MatchingClause+
>     
>     $MatchingClause: "matching" Expression "do" Procedure

A statement may be preceded by a comment describing what the statement, or
next set of statements, does.

The main clause of a statement describes the action to be performed by the
Bali Virtual Machine™ (BVM), possibly conditionally.

An optional on clause provides at least one template expression to compare
with the cause of the exception assigned to the symbol and an associated
procedure to be executed if the template pattern matches.

⚠️  The on clause template expression may specify only some attributes of the
exception to be matched.  This provides a lot of flexibility when grouping
related exception types together.  Note, [expressions](#expressions) will be
covered later in this document.

An example of a statement showing each part is as follows:
```
if $success do {
    ! Do something fun...
} on $exception matching rangeException do {
    ! Handle a range exception.
} matching typeException do {
    ! Handle a type exception.
} matching systemException do {
    ! Handle a system exception.
} matching any do {
    ! Handle anything else...
}
```

There are four types of main clauses that can be included in a statement.
>     $MainClause:
>         FlowControl
>         LocalTransformation
>         MessageHandling
>         RepositoryAccess

We will cover each type in the next sections of this document.  But for now,
here are simple examples of statements showing each type of main clause:
```
! Flow Control
if $success do {
    ! Do something fun...
}

! Local Transformation
define $pi as 3.1415
assign $item := iterator<-getNext()
invoke list<-SortValues()

! Message Handling
send [$hello: "World"] to /bali/examples/greetings

! Repository Access
notarize draft at /bali/examples/contract/v1.2.3
```

⚠️  Notice that flow control statements contain additional procedures making the
definition of a procedure recursive and providing the rich power expected of a
procedural programming language.

## Flow Control
We begin with the flow control main clause types.
>     $FlowControl:
>         IfClause
>         SelectClause
>         WhileClause
>         WithClause
>         ContinueClause
>         BreakClause
>         ReturnClause
>         ThrowClause

### If Clauses
An if clause tells the BVM to execute the specified procedure if the specified
boolean expression is true.
>     $IfClause: "if" Expression "do" Procedure

A simple example of this type of clause is as follows:
```
if size < 0 do {
    return $negative
}
```

⚠️  Notice that there is no `else` clause as in most other languages. The next
type of clause makes an else clause unnecessary.

### Select Clauses
A select clause tells the BVM to evaluate the specified target expression and
then execute the procedure associated with the first matching pattern expression
in a sequence of one or more possible pattern expressions.
>     $SelectClause: "select" Expression MatchingClause+
>     
>     $MatchingClause: "matching" Expression "do" Procedure

⚠️  The possible target [expression](#expressions) types are defined in detail
later in this document.

This type of statement corresponds to a typical `switch` statement in other
programming languages.

A simple example of this type of clause is as follows:
```
select color matching $red do {
    ! Do something red.
} matching $green do {
    ! Do something green.
} matching $blue do {
    ! Do something blue.
} matching any do {
    ! Handle anything else...
}
```

In this example the value of the variable `color` is matched against three
possible symbols (`$red`, `$green` and `$blue`). The last matching block will
match `any` pattern and is like a `default` case in most languages.

⚠️  A `select` clause can also be used to implement a typical multi-conditional
if-then-else style statement as follows:
```
select true matching size < 0 do {
    assign $relationship := "less than"
} matching size = 0 do {
    assign $relationship := "equal to"
} matching any do {
    assign $relationship := "more than"
}
```

In this case, the `select` clause causes the BVM to execute the procedure
associated with the first pattern expression that evaluates as `true` and ignore
the rest. Again, the last pattern matches anything so it corresponds to the
typical `else` part of an if-then-else statement.

### While Clauses
A while clause tells the BVM to repeatedly execute the specified procedure
while the specified boolean expression is true.
>     $WhileClause: "while" Expression "do" Procedure

A simple example of this type of clause is as follows:
```
while size > capacity do {
    assign $capacity *= 2  ! Not enough room so double the capacity.
}
```

### With Clauses
A with clause tells the BVM to iterate through each value in the sequence
expression and perform a procedure once for each value.
>     $WithClause: "with" "each" symbol "in" Expression "do" Procedure

The value of each component from the sequence will be assigned to the symbol
which can then be referenced from within the procedure.

A simple example of this type of clause is as follows:
```
with each $color in list do {
    if color = $violet do {
        return color
    }
    return none
}
```

⚠️  Notice in the example that the comparison of two values uses the "=" operator
rather than the "==" operator as in most other programming languages. This seems
more intuitive and easier to read. See the [expressions](#expressions) section
for more details.

### Continue Clauses
A continue clause tells the BVM to go back to the start of the first statement
in the enclosing with clause or while clause procedure. It essentially
starts the next iteration of the enclosing loop.
>     $ContinueClause: "continue" "loop"

A simple example of this type of clause is as follows:
```
while iterator.hasNext() do {
    assign $value := iterator.getNext()
    if value = none {
        continue loop  ! Skip this one.
    }
    ! Process the value...
}
```

### Break Clauses
A break clause tells the BVM to go to the first statement following the
enclosing with clause or while clause procedure. It essentially exits
out of the enclosing loop.
>     $BreakClause: "break" "loop"

A simple example of this type of clause is as follows:
```
with each $value in set do {
    if value = candidate {
        assign $foundIt := true
        break loop  ! No need to keep looking.
    }
}
```

### Return Clauses
A return clause tells the BVM to return control back to the calling procedure
with an expression as the result. The calling procedure will be the result of a
method invocation.
>     $ReturnClause: "return" Expression

A couple simple examples of this type of clause are as follows:
```
return none  ! There was no result.

return /bali/types/sequences/Binary/v1
```

⚠️  Notice that the result in a return clause is not optional as in most
programming languages.  When there is no return clause at the end of a procedure
the result of the last operation is the default return value.  This makes it
easy to use simple procedures to do substitution in [narratives](#narratives) as
follows:
```
">
    Dear {guestName},
    Welcome to the Bali Nebula™ where we say "Bali is out of this World!".

    Your guide,
    The craterdog
<"
```
The value of the `guestName` variable will replace the `{guestName}`
procedure in the narrative template.

### Throw Clauses
A throw clause tells the BVM to search the exception handler stack for an
exception clause pattern that matches the specified exception expression.  If a
matching exception clause is found the BVM transfers control to the first
statement in that exception clause.
>     $ThrowClause: "throw" Expression

An example of this clause type is as follows:
```
throw typeException
```

## Local Transformation
Next we look at the ways transformations can be made locally.
>     $LocalTransformation:
>         DefineClause
>         AssignClause
>         InvokeClause

### Define Clauses
A define clause tells the BVM to define a local, method-scoped constant with
the result of an expression.
>     $DefineClause: "define" symbol "as" Expression

⚠️  The local constant is managed as a read-only variable rather than a global,
type-scoped constant.  Therefore it cannot be used as the recipient in a
subsequent assign clause.

A couple examples of define clauses are as follows:
```
define $pi as 3.141592

define $phi as (1 + 5^(1/2))/2
```

### Assign Clauses
A assign clause tells the BVM to assign the result of an expression to a recipient
variable or subcomponent of a composite component in various ways.
>     $AssignClause: "assign" Recipient Assignment Expression
>     
>     $Assignment:
>         "?="
>         ":="
>         "+="
>         "-="
>         "*="
>         "/="
>         "&="
>     
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol

Each assignment operation has different semantics associated with it based on the
leading character:
 * `?=` The recipient is assigned the value of the expression if it doesn't already have a value.
 * `:=` The recipient is assigned the value of the expression.
 * `+=` The recipient is assigned the value of the recipient plus the expression.
 * `-=` The recipient is assigned the value of the recipient minus the expression.
 * `*=` The recipient is assigned the value of the recipient times the expression.
 * `/=` The recipient is assigned the value of the recipient divided by the expression.
 * `&=` The recipient is assigned the value of the recipient concatenated with
   the expression.

The semantics of the characters preceding the equals sign are, in general,
consistent throughout Bali, A colon is always used for assignment, and the
arithmetic operations are always used for arithmetic.

An example of each type of assignment follows:
```
$foo := "bar"

$capacity ?= default

$index += 1

$address -= 4

$magnitude *= 10

$evens /= 2

$filename &= suffix
```

### Invoke Clauses
An invoke clause tells the BVM to invoke a method on a component.
>     $InvokeClause: "invoke" Method

⚠️  [Methods](#methods) and how they are invoked are covered in
detail later in this document.

An example of each type of method invocation is as follows:
```
invoke list<-sortValues()  ! This is done synchronously.

invoke service<~submitOrder(order)  ! This is done asynchronously.
```

## Message Handling
Now we look at the message handling main clause types.
>     $MessageHandling:
>         SendClause
>         ReceiveClause
>         AcceptClause
>         RejectClause
>         PublishClause

### Send Clauses
A send clause tells the BVM to place a message into a named message bag in the
Bali Nebula™.  Other processes can then receive the message from the same
message bag.
>     $SendClause: "send" Message "to" Bag
>     
>     $Message: Expression
>     
>     $Bag: Expression  ! The global name of the message bag.

An example of this clause type is as follows:
```
send [
    $question: "Why aren't the messages in message bags ordered?"
    $answer: ">
        The messages are received and stored by servers that are distributed
        across the Bali Nebula™ so the order that they are received is
        meaningless, or at least "relative" according to Einstein.
    <"
] to /bali/FAQs
```

### Receive Clauses
A receive clause tells the BVM to select a random message from a message bag in
the Bali Nebula™ and assign it to a recipient variable or subcomponent of a
composite component.  The message is leased to the calling process for
processing until the lease runs out or the calling process accepts or rejects
the message.  This leasing model is derived from the
[tuple space](https://en.wikipedia.org/wiki/Tuple_space) concept.
>     $ReceiveClause: "receive" Recipient "from" Bag  ! Returns a message.
>    
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol
>     
>     $Bag: Expression  ! The global name of the message bag.

⚠️  The recipient of an assignment can be either the symbol for a variable or an
indexed subcomponent within a named composite component.  The
[subcomponent](#subcomponents) expression is defined in more
detail later in this document.

An example of this clause type is as follows:
```
receive $order from /acme/orders/new
```

### Accept Clauses
An accept clause tells the BVM that the calling process has successfully handled
a message it received from a named message bag in the Bali Nebula™.
>     $AcceptClause: "accept" Message "from" Bag
>     
>     $Message: Expression
>     
>     $Bag: Expression  ! The global name of the message bag.

⚠️  If a message is accepted it is removed permanently from the shared message
bag, otherwise when the lease expires the message is available to other
processes that want to receive it.

An example of this clause type is as follows:
```
accept order from /acme/orders/new
```

### Reject Clauses
A reject clause tells the BVM that the calling process was unable to handle a
message it received from a named message bag in the Bali Nebula™.
>     $RejectClause: "reject" Message "from" Bag
>     
>     $Message: Expression
>     
>     $Bag: Expression  ! The global name of the message bag.

⚠️  If the message is rejected it is returned to the message bag, and is
available to other processes that want to receive it.

An example of this clause type is as follows:
```
reject request from /acme/support
```

### Publish Clauses
A publish clause tells the BVM to publish a message as a global event to the
Bali Nebula™.
>     $PublishClause: "publish" Message
>     
>     $Message: Expression

⚠️  Other processes that are interested in that type of event will be notified
asynchronously of its occurrence.

An example of this clause type is as follows:
```
publish [
    $type: $update
    $before: /bali/types/elements/Angle/v1.2
    $after: /bali/types/elements/Angle/v1.3
]
```

## Repository Access
And finally, we look at the document repository access main clause types.
>     $RepositoryAccess:
>         SaveClause
>         RetrieveClause
>         DiscardClause
>         NotarizeClause
>         InspectClause
>         CheckoutClause

### Save Clauses
A save clause tells the BVM to save a draft document in the Bali Nebula™. It
returns a citation to the saved document which is assigned to a recipient
variable or subcomponent of a composite component and can later be used to
retrieve the draft document.
>     $SaveClause: "save" Draft "to" Recipient  ! The recipient receives a citation.
>     
>     $Draft: Expression
>     
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol

A couple of examples of this clause type are as follows:
```
save draft to $citation

save drafts[current] to citations[current]
```

### Retrieve Clauses
A retrieve clause tells the BVM to retrieve from the Bali Nebula™ the cited
draft document and assign it to a recipient variable or subcomponent of a
composite component.
>     $RetrieveClause: "retrieve" Recipient "from" Citation
>     
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol
>     
>     $Citation: Expression  ! A citation to a draft document.

An example of this clause type is as follows:
```
retrieve $draft from citation
```

### Discard Clauses
A discard clause tells the BVM to discard the cited draft document from the
Bali Nebula™.  It can no longer be retrieved once it has been discarded.
>     $DiscardClause: "discard" Citation
>     
>     $Citation: Expression  ! A citation to a draft document.

⚠️  Only draft documents can be discarded.

An example of this clause type is as follows:
```
discard citation  ! The citation was to a draft document in the repository.
```

### Notarize Clauses
A notarize clause tells the BVM to digitally notarize a draft document and save
it permanently in the Bali Nebula™ as a notarized document associated with a
named location.  The named location can later be used to inspect the notarized
document.  The draft document will no longer be available to be retrieved.
>     $NotarizeClause: "notarize" Draft "as" Location
>     
>     $Draft: Expression
>     
>     $Location: Expression  ! The global name of a document.

An example of this clause type is as follows:
```
notarize report as /bali/cool-things-R-us/reports/2020/Q3/v1.4
```

### Inspect Clauses
An inspect clause tells the BVM to assign a copy of a named notarized document
from the Bali Nebula™ to a recipient variable or subcomponent of a composite
component.
>     $InspectClause: "inspect" Recipient "at" Location
>     
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol
>     
>     $Location: Expression  ! The global name of a document.

An example of this clause type are as follows:
```
inspect report$ at /bali/cool-things-R-us/reports/2020/Q3/v1.4
```

### Checkout Clauses
A checkout clause tells the BVM to checkout from the Bali Nebula™ a new draft
copy of a notarized document at a named location.  The new draft will have a
new version number based on the current version number.  An optional level may
be included specifying which version level should be incremented.  If no level
is specified the right-most version number is incremented.
>     $CheckoutClause: "checkout" Recipient AtLevel? "from" Location
>    
>     $Recipient:
>         Variable
>         Subcomponent
>     
>     $Variable: symbol
>     
>     $AtLevel: "at" "level" Expression
>     
>     $Location: Expression  ! The global name of a document.

Some examples of this clause type are as follows:
```
checkout $draft from /acme/products/WizBang/v1.2  ! Returns draft v1.3

checkout $draft at level 1 from /acme/products/WizBang/v1.2  ! Returns draft v2

checkout $draft at level 3 from /acme/products/WizBang/v1.2  ! Returns draft v1.2.1
```

⚠️  Notice that there is never a value of 0 in a version level.

This concludes our discussion of the four main clause types within statements.
Now it is finally time to look at expressions in general since they are
frequently referenced in the preceding sections.

## Expressions
An expression is a fundamental building block for many types of statements.
Each expression returns a value at run-time usually after completing some simple
processing to determine the value.
>     $Expression: Subject Predicate*

An expression consists of a subject that is operated on by zero or more
predicates.

### Recursion
As will be seen in subsequent sections of this document, both subjects and
predicates may contain expressions themselves forming recursive relationships.
This is fine as long as the contained expression is not the first token or rule
in the subject (i.e. left-recursive).  Left recursion often shows some confusion
in the language design and is not generally efficient—if at all possible—to
implement.

## Subjects
We will cover the various types of subjects first and then look at the
predicates that can operate on them.
>     $Subject:
>         Component
>         Subcomponent
>         Precedence
>         Referent
>         Complement
>         Inversion
>         Magnitude
>         Function
>         Method
>         Value

The definition of a [component](#documents) is found at the beginning of our
language specification so there is no need to go into the details of it here.
We begin, therefore, with the definition of what a subcomponent is.

### Subcomponents
Since components may be primitive or composite, we have the concept of a
subcomponent that resides within a composite component.  The subcomponent is an
indexed item or attribute within a collection component.
>     $Subcomponent: identifier "[" Index+ "]"
>     
>     $Index:
>         Value
>         Primitive
>     
>     $Value: identifier
>     
>     $Primitive:
>         Element
>         Sequence

⚠️  A sequence of index expressions is used to identify the location of a
subcomponent within the composite component. The sequence of indices must
contain at least one index.

Index types differ depending on the type of composite component to which the
index is referring:
 * For a sequence, range or collection of items, the index must be an ordinal
 number in the range `[1..size]` for the size of the sequence, range or
 collection of items.
 * For a collection of attributes, the index must be a primitive component
 type and must match one of the keys in the collection of attributes.

In either case, the indices can be used to traverse a composite component to
retrieve a specific subcomponent from the composite component.

Here are a few examples of subcomponent expressions:
```
colors[index]

order[$address]

customers[
    175
    $firstName
]
```

And here is an example of accessing the subcomponents of a named composite
component:
```
$heroine: [
    $firstName: "Elizabeth"
    $lastName: "Bennet"
    $address: [
        "Longbourn Estate"
        "Hertfordshire"
        "England"
    ]
]

assign name := heroine[$lastName]
assign address := heroine[$address, 1]
assign county := heroine[$address, 2]
```

⚠️  Notice that using a sequence of indices makes it possible to access any depth
of attribute within a named composite component. Also, when declaring the
`$heroine` variable a symbol (with a "$") is used but when accessing its
attributes an identifier (no "$") is used.

### Precedences
When the default left-to-right precedence ordering and associativity of an
expression is not what is required, an explicit precedence can be stated by
embedding it in parentheses.
>     $Precedence: "(" Expression ")"

Here are a few examples of explicit precedence expressions:
```
NOT (a and b)

x * (y + z)

z ^ (n + 1)
```

### Referents
When the result of an expression references something else—the referent, it
can be dereferenced by prepending an "@" character to the expression.
>     $Referent: "@" Reference
>     
>     $Reference:
>         Component
>         Subcomponent
>         Referent
>         Function
>         Method
>         Value

Here are a few examples of referent expressions:
```
@nextSymbol

@<https://google.com>

@/bali/types/elements/Number/v1
```

### Complements
The logical complement of an expression is supported using the complement
operation.
>     $Complement: "not" Logical
>     
>     $Logical:
>         Component
>         Subcomponent
>         Precedence
>         Referent
>         Complement
>         Function
>         Method
>         Value

Here are a few examples of complement expressions:
```
not true

not aBoolean

not aProbability
```

⚠️  Notice that the complement operation also works on probabilities.

### Inversions
The Bali language provides three different mathematical inversion operations.
>     $Inversion: Inverse Numerical
>     
>     $Inverse:
>         "-"
>         "/"
>         "*"
>     
>     $Numerical:
>         Component
>         Subcomponent
>         Precedence
>         Referent
>         Inversion
>         Magnitude
>         Function
>         Method
>         Value

Here are a few examples of inversion expressions:
```
-x

/50%     ! This results in 200%

*(3+4i)  ! This results in 3-4i
```

### Magnitudes
The mathematical norm of a complex number is often known as its magnitude.  But
magnitude can also apply to the size of something like a sequence or collection
of things.
>     $Magnitude: "|" Expression "|"

Here are a few examples of magnitude expressions:
```
|x|

|3-4i|  ! The result is 5.

|1e^~πi|  ! The result is 1.

|"Hello, 世界!"|  ! The result is 10 glyphs long.
```

### Functions
A function expression results in a call to one of the intrinsic functions
supported by the BVM.
>     $Function: identifier "(" Argument* ")"
>     
>     $Argument:
>         Value
>         Component

Here are a few examples of function expressions:
```
now()  ! Returns the current moment.

size(collection)

getItem(collection, index)

setAttribute(collection, key, value)
```

### Methods
A method expression invokes the procedure associated with the specified method
defined in the class of the specified instance variable.
>     $Method: identifier Invocation identifier "(" Argument* ")"
>     
>     $Invocation:
>         "<-"  ! The method is invoked synchronously.
>         "<~"  ! The method is invoked asynchronously.
>     
>     $Argument:
>         Value
>         Component

⚠️  Notice that the procedure may be invoked synchronously ("<-") or
asynchronously ("<~").

Here are a few examples of method expressions:
```
list<-sort()

catalog<-getValue($violet)

queue<~close()
```

The result of the method expression may be ignored using a [invoke clause](#invoke-clauses)
or assigned to a recipient using a [assign clause](#assign-clauses):
```
invoke list<-sort()

assign $flower := catalog<-getValue($violet)

invoke queue<~close()  ! The queue is closed asynchronously.
```

## Predicates
Now we will cover the various types of predicate operations that can be
performed on the subject of an expression.
>     $Expression: Subject Predicate*
>     
>     $Predicate: Operation Expression
>     
>     $Operation:
>         Comparison
>         Logical
>         Arithmetic
>         Lexical

⚠️  Note that an expression may have no predicate at all and is only the result
of the evaluated subject.

### Comparison
There are several ways to compare two expressions using a comparison operation.
>     $Comparison:
>         "<"
>         "="
>         ">"
>         "is"
>         "matches"

Here are a few examples of the use of comparison operations:
```
n < 0

size = 0

angle > ~π

@thisName is @thatName  ! The two names reference the same component.

string matches pattern
```

### Logical
The standard logic operations are supported using boolean operations.
>     $Logical:
>         "and"
>         "san"
>         "ior"  ! Inclusive OR
>         "xor"  ! Exclusive OR

Here are a few examples of the use of logical operations that show how
the definitions of each operation are related:
```
(a san b) = (a and not b)

(a xor b) = (a san b) ior (b san a)
```

⚠️  The addition of the "san" operation makes the construction of the full 16
[truth functions](https://en.wikipedia.org/wiki/Truth_function#Table_of_binary_truth_functions) easier to implement.

### Arithmetic
Numerical components can be manipulated using arithmetic operations.
>     $Arithmetic:
>         "+"
>         "-"
>         "*"
>         "/"
>         "%"  ! Remainder
>         "^"  ! Power

Here are a few examples of the use of arithmetic operations:
```
n + 1

1 - x

2 * ~π

(a * b) + (c * d)

opposite / adjacent

value % base

2 ^ (n - 1)
```

### Lexical
Sequential components can be chained together to form longer sequences using a
lexical operation.
>     $Lexical:
>         "&"  ! Concatenation

Here are a few examples of the use of lexical operations:
```
firstName & lastName

[1, 2, 3] & [4, 5, 6]

existingCustomers & newCustomers
```

And that wraps up our discussion of all the language concept defined within the
Bali Document Language™.

## Example Program
Putting all of these concepts together we demonstrate the implementation of the
Towers of Hanoi puzzle solver:
```
[
    $parent: none
    $description: ">
        This class encapsulates a /Tower of Hanoi/ game with three pegs (A, B, and C) and a
        parameterized number of disks. To play the game do the following:
        
         # Initialize a game with 3 disks.
        `$game := [:]($type: /bali/examples/TowerOfHanoi/v1)`
        
         # Play the game.
        `game.play()`
        
        The output should be:
        `
         1. Move top disk on peg A to peg C
         2. Move top disk on peg A to peg B
         3. Move top disk on peg C to peg B
         4. Move top disk on peg A to peg C
         5. Move top disk on peg B to peg A
         6. Move top disk on peg B to peg C
         7. Move top disk on peg A to peg C
        `
    <"(
        $mediaType: "application/bsmd"
    )
    $attributes: [
        $pegs: [
            $description: ">
                The three pegs (A, B and C) that are used to hold the disks.
            <"(
                $mediaType: "application/bsmd"
            )
            $type: /bali/collections/Catalog/v1(
                $keyType: /bali/strings/Symbol/v1
                $valueType: /bali/collections/Stack/v1(
                    $itemType: /bali/elements/Number/v1(
                        $range: [1..10]
                    )
                )
            )
        ](
            $type: /bali/aspects/Attribute/v1
        )
        $steps: [
            $description: ">
                The steps needed to move the disks.
            <"(
                $mediaType: "application/bsmd"
            )
            $type: /bali/collections/List/v1(
                $itemType: /bali/strings/Text/v1
            )
        ](
            $type: /bali/aspects/Attribute/v1
        )
    ](
        $type: /bali/collections/Catalog/v1(
            $valueType: /bali/aspects/Attribute/v1
        )
    )
    $operations: [
        $play: [
            $description: ">
                This procedure causes the game to (re)initialize itself and play the game.
            <"(
                $mediaType: "application/bsmd"
            )
            $parameters: [
                $numberOfDisks: [
                    $description: ">
                        The number of disks.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/elements/Number/v1(
                        $range: [1..10]
                    )
                ](
                    $type: /bali/aspects/Parameter/v1
                )
            ](
                $type: /bali/collections/Catalog/v1(
                    $valueType: /bali/aspects/Parameter/v1
                )
            )
            $type: /bali/collections/Catalog/v1(
                $keyType: /bali/elements/Number/v1(
                    $range: [1..10]
                )
                $valueType: /bali/strings/Text/v1
            )
        ](
            $type: /bali/aspects/Operation/v1
        )
        $moveTower: [
            $description: ">
                This procedure causes the game to move a tower of disks of a certain height
                from one peg to another peg using a third peg as a buffer.
            <"(
                $mediaType: "application/bsmd"
            )
            $parameters: [
                $height: [
                    $description: ">
                        The height of the tower to be moved.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/elements/Number/v1(
                        $range: [1..10]
                    )
                ](
                    $type: /bali/aspects/Parameter/v1
                )
                $fromPeg: [
                    $description: ">
                        The peg from which the disks originate.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/strings/Text/v1
                ](
                    $type: /bali/aspects/Parameter/v1
                )
                $toPeg: [
                    $description: ">
                        The peg to which the disks should be moved.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/strings/Text/v1
                ](
                    $type: /bali/aspects/Parameter/v1
                )
                $withPeg: [
                    $description: ">
                        The peg to use to buffer the disks during the move.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/strings/Text/v1
                ](
                    $type: /bali/aspects/Parameter/v1
                )
            ](
                $type: /bali/collections/Catalog/v1(
                    $valueType: /bali/aspects/Parameter/v1
                )
            )
        ](
            $type: /bali/aspects/Operation/v1
            $access: $private
        )
        $moveDisk: [
            $description: ">
                This procedure causes the game to move the top disk from one peg to another.
            <"(
                $mediaType: "application/bsmd"
            )
            $parameters: [
                $fromPeg: [
                    $description: ">
                        The peg from which the disk originates.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/strings/Text/v1
                ](
                    $type: /bali/aspects/Parameter/v1
                )
                $toPeg: [
                    $description: ">
                        The peg to which the disk should be moved.
                    <"(
                        $mediaType: "application/bsmd"
                    )
                    $type: /bali/strings/Text/v1
                ](
                    $type: /bali/aspects/Parameter/v1
                )
            ](
                $type: /bali/collections/Catalog/v1(
                    $valueType: /bali/aspects/Parameter/v1
                )
            )
        ](
            $type: /bali/aspects/Operation/v1
            $access: $private
        )
    ](
        $type: /bali/collections/Catalog/v1(
            $valueType: /bali/aspects/Operation/v1
        )
    )
    $methods: [
        $play: [
            $procedure: {
                define $numberOfPegs as 3
                assign target[$pegs] := [
                    "peg A": [ ](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1(
                                $range: [1..10]
                            )
                        )
                    )
                    "peg B": [ ](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1(
                                $range: [1..10]
                            )
                        )
                    )
                    "peg C": [ ](
                        $type: /bali/collections/Stack/v1(
                            $itemType: /bali/elements/Number/v1(
                                $range: [1..10]
                            )
                        )
                    )
                ]
                assign target[$steps] := [ ]
                assign $disks := range(numberOfDisks 1)
                with each $n in disks do {
                    assign $pegA := target[$pegs "peg A"]
                    invoke pegA<-addItem(n)
                }
                invoke target<-moveTower(numberOfDisks "peg A" "peg C" "peg B")
                assign $steps := target[$steps]
                return steps<-asCatalog()
            }
            $bytecode: '>
                :3801:2805:c012:280b:c012:2808:2802:c012:2804:2803:c012:2806
                :2809:c862:2801:d075:d874:d874:d874:c880:d009:d001:280c:c012
                :2808:2802:c012:2804:2803:c012:2806:2809:c862:2801:d075:d874
                :d874:d874:c880:d009:d001:280d:c012:2808:2802:c012:2804:2803
                :c012:2806:2809:c862:2801:d075:d874:d874:d874:c880:d009:d001
                :d874:4800:3801:2807:c047:d874:4800:3802:2801:d062:8001:6001
                :e004:8002:6002:e003:185c:6002:e006:8003:3801:2805:d00a:280b
                :d00a:c047:6003:d001:e801:8004:004b:0000:3801:c047:3802:d001
                :280b:d001:280d:d001:280c:d001:e805:8004:3801:2807:d00a:e002
                :5000
            <'(
                $encoding: $base16
                $mediaType: "application/bcod"
            )
            $arguments: [
                $target: none
                $numberOfDisks: none
            ]
            $variables: [
                $disks
                $iterator-2
                $n
                $result-1
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $messages: [
                $addItem
                $asCatalog
                $hasNext
                $iterator
                $moveTower
                $next
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $addresses: [
                "1.EvaluateStatement": 1
                "2.EvaluateStatement": 63
                "3.EvaluateStatement": 68
                "4.WithStatement": 72
                "4.1.ConditionClause": 75
                "4.1.1.EvaluateStatement": 81
                "4.ConditionRepeat": 91
                "4.WithStatementDone": 92
                "5.EvaluateStatement": 93
                "6.ReturnStatement": 105
            ](
                $type: /bali/collections/Catalog/v1(
                    $keyType: /bali/strings/Text/v1
                    $valueType: /bali/interfaces/Discrete/v1
                )
            )
        ](
            $type: /bali/aspects/Method/v1
        )
        $moveTower: [
            $procedure: {
                if height do {
                    assign $height -= 1
                    invoke target<-moveTower(height fromPeg withPeg toPeg)
                    invoke target<-moveDisk(fromPeg toPeg)
                    invoke target<-moveTower(height withPeg toPeg fromPeg)
                }
            }
            $bytecode: '>
                :0000:3802:1828:3801:c047:3802:2801:d021:d001:3803:d001:3805
                :d001:3804:d001:e802:8001:3801:c047:3803:d001:3804:d001:e801
                :8001:3801:c047:3802:2801:d021:d001:3805:d001:3804:d001:3803
                :d001:e802:8001:6001:5000
            <'(
                $encoding: $base16
                $mediaType: "application/bcod"
            )
            $arguments: [
                $target: none
                $height: none
                $fromPeg: none
                $toPeg: none
                $withPeg: none
            ]
            $variables: [
                $result-1
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $messages: [
                $moveDisk
                $moveTower
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $addresses: [
                "1.IfStatement": 1
                "1.1.ConditionClause": 2
                "1.1.1.EvaluateStatement": 4
                "1.1.2.EvaluateStatement": 18
                "1.1.3.EvaluateStatement": 26
                "1.IfStatementDone": 40
            ](
                $type: /bali/collections/Catalog/v1(
                    $keyType: /bali/strings/Text/v1
                    $valueType: /bali/interfaces/Discrete/v1
                )
            )
        ](
            $valueType: /bali/aspects/Method/v1
        )
        $moveDisk: [
            $procedure: {
                assign $fromPeg := target[$pegs fromPeg]
                assign $disk := fromPeg<-removeItem()
                assign $toPeg := target[$pegs toPeg]
                invoke toPeg<-addItem(disk)
                assign $steps := target[$steps]
                invoke steps<-append("Move disk {disk} from {fromPeg} to {toPeg}.")
            }
            $bytecode: '>
                :3801:2805:d00a:3802:d00a:e003:8001:3801:2805:d00a:3803:d00a
                :c047:6001:d001:e801:8002:3801:2807:d00a:c047:280a:d001:e802
                :8002:6002:5000
            <'(
                $encoding: $base16
                $mediaType: "application/bcod"
            )
            $arguments: [
                $target: none
                $fromPeg: none
                $toPeg: none
            ]
            $variables: [
                $disk
                $result-1
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $messages: [
                $addItem
                $append
                $removeItem
            ](
                $type: /bali/collections/Set/v1(
                    $itemType: /bali/strings/Symbol/v1
                )
            )
            $addresses: [
                "1.EvaluateStatement": 1
                "2.EvaluateStatement": 8
                "3.EvaluateStatement": 18
            ](
                $type: /bali/collections/Catalog/v1(
                    $keyType: /bali/strings/Text/v1
                    $valueType: /bali/interfaces/Discrete/v1
                )
            )
        ](
            $type: /bali/aspects/Method/v1
        )
    ](
        $type: /bali/collections/Catalog/v1(
            $valueType: /bali/aspects/Method/v1
        )
    )
    $literals: [
        1
        /bali/collections/Stack/v1
        /bali/elements/Number/v1
        $itemType
        $pegs
        $range
        $steps
        $type
        ".."
        "Move disk {disk} from {fromPeg} to {toPeg}."
        "peg A"
        "peg B"
        "peg C"
    ](
        $type: /bali/collections/Set/v1
    )
](
    $type: /bali/types/Class/v1
    $tag: #1M9WB8VXAWP8A0T1K3MHWD4ZFBM3MG7T
    $version: v1
    $permissions: /bali/permissions/public/v1
    $previous: none
)
```
