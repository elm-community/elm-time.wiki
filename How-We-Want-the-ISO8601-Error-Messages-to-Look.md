# Introduction

Evan has introduced an **[advanced error messaging capability](https://github.com/elm-tools/parser/blob/2.0.1/README.md)** in his **[parser](https://github.com/elm-tools/parser/blob/2.0.1/README.md)**.  Using it requires a thoughtful approach which is discussed here.

# ISO8601 as Related to Parsing Errors

Here's an example of a complete ISO8601 string:

```iso8601
1992-05-29T12:25:12.100-01:00
```

As discussed elsewhere, this parser attempts to be as accepting as possible for "variations" in interpreting ISO8601 strings.  This is accomplished by making each digit-sequence fixed width (with the exception of the offset "fraction") while making as many of the delimiters optional as possible.

Hence these parsing assumptions are important when error message formats are discussed.

# Parsing Assumptions

## Following components are required:

One side-effect of requiring all of these is that, if they are fixed with, then the delimiters separating them can be optional:

* Year
* Month
* Day of Month
* Hour
* Minute
* Second

Hence, they are defined to be fixed width.

## Optional Components:

These components are optional and require preamble delimiters to alert the parser that they exist:

* Fraction offset
* Timezone offset

### Fraction Offset

The fraction offset occurs after the **second** digit sequence.

* The '.' character identifies that the fraction offset exists
* A digit sequence follows that must have at least 1 digit.
* There may be more than 3 digits; however fraction is rounded down to 3 digits (milliseconds)

### Timezone offset

The **timezone offset** occurs after the **second** digit sequence if the **fraction offset** does not exist; otherwise it occurs after the **fraction offset**.

* If the **timezone offset** is not specified, the the 'Z' character is substituted as an end-of-string separator.
* Otherwise one of the delimiters '-' or '+' is required to identify that the **timezone offset** exists.

### Timezone-hour offset

*TODO*

### Timezone-minute offset

*TODO*

The timezone-minute offset rules are subtle:

* Requires that the **timezone hour offset** exists; this is appended after it.
* But the **timezone-minute offset** is not required.
* Like the **timezone-hour offset**, this is fixed-width
* The ':' separator between them is optional.
