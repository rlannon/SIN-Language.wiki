# Overview

The lexer simply reads through an ASCII-encoded text file and produces symbols according to what is in the file. It is implemented through the `Lexer` class, in `Lexer.h` and `Lexer.cpp`.

# Tokens

All tokens are composed of a _type_ and a _value_. These tokens range from a single character to a large string of characters.

## Types

There are 7 token types recognized by the lexer:
1. Keyword (`kwd`)
2. Operator (`op_char`)
3. Punctuation (`punc`)
4. String literal (`str`)
5. Integer literal (`int`)
6. Floating-point decimal literal (`float`)
7. Boolean literal (`bool`)
8. Identifier (`ident`)

## Values

The _value_ of a token is the actual token that is present; for example, a token of type _punc_ might have a value of "}", while a token of type _ident_ might have a value of "myInt".

### Keywords

There is a list of reserved words in SIN for keywords that are used by the programming language itself. These are:
* alloc
* and
* bool
* def
* else
* float
* if
* int
* let
* or
* ptr
* raw
* return
* string
* void
* while
* xor

If these reserved words are encountered by the parser, it will assume the program is trying to use their function. Therefore, it is illegal to name a variable or function after a keyword.

# Lexer Functions and Use
The entry function for the Lexer is `read_next()`; it returns a tuple containing the next token's *type* and *value*. These can then be written to a file for use in the Parser. For use in the parser, the values should be written sequentially, each on their own line.

## Utility functions

The Lexer class contains a number of utility functions, some often used as predicate functions.

### `tuple<string, string> read_next()`
The function will first use the `read_while` function to ignore any whitespace; upon hitting a non-whitespace character (anything but the space, the tab, and the newline characters), it will use `peek()` to see what that character is. Provided it isn't `EOF` (in which case it will exit), it will make a decision about what to do based on what the character is.

If the next character is "#", it signals to the Lexer to skip everything after it *through the next newline character (\n)*. As long as it continues to read commented lines, it will skip over them.

If the character read is a digit, the Lexer will use `regex_search` to see if there is a decimal point in the string of numbers following the first one. If there is, the type will be `float`; else, it will be `int`.

Punctuation marks will be read one at a time, so we do not use `read_while`.

If the character is an `op_char`, we have to see whether it is an asterisk, as that is used for pointer dereferences. Some operators are multiple characters (e.g., "<=" or "!=" for "less than or equal to" and "not equal to", respectively), and so we want to continue reading the operator characters in *as long as they are not asterisks*. This allows the Parser to evaluate pointer dereferences more easily, as parsing multiple-dereferenced pointers is done by parsing dereferences inside-out (`***ptr` is executed by dereferencing ptr, then dereferencing that ptr, then dereferencing that ptr). Additionally, no operation except pointer dereferencing uses multiple asterisks.
