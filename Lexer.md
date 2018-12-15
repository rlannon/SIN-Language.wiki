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