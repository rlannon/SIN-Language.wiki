A "Hello, world!" program in SIN is very simple:

`@print("Hello, world!")`

Like other C-Style languages, function calls contain a name and parameters in parentheses. Unlike C, however, function calls are always preceded by an `@` symbol. This will serve as a differentiation between references to the function and actual calls to the function itself, although this feature is not yet fully-implemented (like many other features of the language).

Within the SIN interpreter, `print` is more or less an alias for `std::cout` in C++, though it does not support multiple arguments.