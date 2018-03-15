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

* Fraction
* Timezone offset

### Fraction

The **fraction** occurs after the **second** digit sequence.

* The '.' character identifies that the **fraction** exists
* A digit sequence follows that must have at least 1 digit.
* There may be more than 3 digits; however fraction is rounded down to 3 digits (milliseconds)

### Timezone offset

The **timezone offset** occurs after the **second** digit sequence if the **fraction** does not exist; otherwise it occurs after the **fraction**.

* If the **timezone offset** is not specified, the the 'Z' character is substituted as an end-of-string separator.
* Otherwise one of the delimiters '-' or '+' is required to identify that the **timezone offset** is before or after **UTC**.

If the **timezone-offset** exists, then it consists of:

1.  As mentioned above, a '-' or '+' to indicate polarity: it is always followed by a zero-padded 2-digit entry for the **hours**.
1.  Optionally a **minutes** section can be appended.  This consists of the delimiter ':' followed by another zero-padded 2-digit entry.

# Error Message Analysis:

Here we assemble the error message needs given the parsing above.

## Error Message Categories

Given the above parsing assumptions, the categories of parsing errors are:

1.  Required delimiter is missing.
1.  Delimiter character isn't the correct one for the delimiter's position in the string.
1.  Digit-sequence has wrong length.
1.  Digit-sequence is out of range.
1.  Date day-of-month is too large for the associated year and month.

## What Information Should Be Contained in the Error Message?

In accordance with the "Elm Way", error messages should bend-over-backwards to be helpful.  Hence:

###  Identify the digit sequence or delimiter by name.

> "The 'day-of-month', 29, is too large for its associated 'year' (2007) and 'month' (February)."

###  Why the parser can't accept the digit-sequence or delimiter.

> "The digits for the timezone offset for 'hours' is missing.

###  A template

A template is used to precisely yet succinctly define where the error is occurring.  Hence, given the error message: `the fraction delimiter, '.', is present but is not followed by its associated digit-sequence for the fraction value itself.`

```
          1992-05-29T12:25:12.-01:00
                             ^^
```
The above template uses pointer characters to identify precisely the part of the ISO8601 string where the problem is located. 

### Suggestions on how to solve the problem.

For example, for the above error, here's an example of how to fix it:

> "The fraction must consist of 1 to 6 digits, but internally will be rounded to the 3 (or fewer if fewer than 3 are provided) most-significant digits."

### Provide name of the `DateTime` component where the error is happening.

There are **three** components:

1.  The **Date**
1.  The **Time** (includes the **fraction**)
1.  The **Timezone Offset**

Example:

> "The 'day-of-month', 29, is too large for its associated 'year' (2007) and 'month' (February) within the **date** component."

*Feedback wanted: is this useful?  Or can the **component** be assumed from the template?*

