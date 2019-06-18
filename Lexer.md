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

### File Utilities

There are 3 file utility functions:
* `bool eof()` - Tests whether there are any more characters left in the file by peeking at the next character and checking if it is `EOF`. This allows the Lexer to check end of file more safely than using `ios::eof()`
* `char peek()` - As long as `EOF` has not been reached, returns the next character in the file without advancing the position. More or less equivalent to `istream::eof()`, the difference being it checks for `EOF` before returning the character.
* `char next()` - As long as `EOF` has not been reached, returns the next character in the file and advances the position by one character. Similar to `istream::get()`, but checks for `EOF` before advancing.


### Character Tests
There are also a number of static functions to test whether a character is of a particular type. They all rely on the function
 `bool match_character(char ch, string expression)`
that will use the regular expression *expression* to try and match the character *ch*. The calls to these functions are used in conjunction with `static const string` expressions to match against the various types of characters in the lexer. These are the particularly long or complicated expressions that are used often enough to warrant their own const string expressions. These are:
* `punc_exp` - a regular expression to test for our punctuation characters
* `op_exp` - a regular expression to test for operator characters
* `id_exp` - a regular expression to test for valid id characters
* `bool_exp` - a regular expression to test for Boolean literals
The character tests are straightforward; they use `match_character` and the appropriate expression to test whether the character passed into the function is a match (according to the name of the function -- `is_whitespace` tests for whitespace, etc.).

### `void read_while(bool (*predicate)(char))`
This function will continue to skip through characters in the file so long as the predicate function returns `true`. For example,

`read_while(&is_whitespace)`
will continue to skip characters so long as `is_whitespace` returns `true` (so it will skip all spaces, tabs, and newline characters).

### `lexeme read_next()`
The function will first use the `read_while` function to ignore any whitespace; upon hitting a non-whitespace character (anything but the space, the tab, and the newline characters), it will use `peek()` to see what that character is. Provided it isn't `EOF` (in which case it will exit), it will make a decision about what to do based on what the character is.

If the next character is "/", the Lexer will peek ahead to the next character to determine whether the slash is part of a comment indication (comments begin with `//`, like in C/C++), or a division operator. If it is a comment, it will skip the rest of the line (reading until a `\n` character is hit).

If the character read is a digit, the Lexer will use `regex_search` to see if there is a decimal point in the string of numbers following the first one. If there is, the type will be `float`; else, it will be `int`.

Punctuation marks will be read one at a time, so we do not use `read_while`.

If the character is an `op_char`, we have to see whether it is an asterisk, as that is used for pointer dereferences. Some operators are multiple characters (e.g., "<=" or "!=" for "less than or equal to" and "not equal to", respectively), and so we want to continue reading the operator characters in *as long as they are not asterisks*. This allows the Parser to evaluate pointer dereferences more easily, as parsing multiple-dereferenced pointers is done by parsing dereferences inside-out (`***ptr` is executed by dereferencing ptr, then dereferencing that ptr, then dereferencing that ptr). Additionally, no operation except pointer dereferencing uses multiple asterisks.
