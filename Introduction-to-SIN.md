# Overview

SIN is a C-style language, taking certain features from C and other C-style languages like Java and Python as well as new ones, combining them into a simple imperative programming language. SIN will continue to grow in complexity as features are added to it.

As a sidenote, the name of the language is Spanish for "nothing"; this is because if someone asked you "what are the practical uses for SIN?", you would say "nothing".

# The "Hello, world!" Program

A "Hello, world!" program in SIN is very simple:

`@print("Hello, world!");`

Like other C-Style languages, function calls contain a name and parameters in parentheses. Unlike C, however, function calls are always preceded by an `@` symbol. This will serve as a differentiation between references to the function and actual calls to the function itself, although this feature is not yet fully-implemented (like many other features of the language). Finally, like C/C++, the statement is terminated with a semicolon.

Within the SIN interpreter, `print` is more or less an alias for `std::cout` in C++, though it does not support multiple arguments. You _may_ pass it expressions, but they must all be of the same type (i.e., you cannot pass it a string concatenated with a variable of type `int`, as there must be an explicit type conversion; currently, implicit conversions are not supported).