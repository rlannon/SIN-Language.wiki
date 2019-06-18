This page details how functions are used in code as well as how they are implemented in the parser and interpreter.

# Overview

There are two types of functions in SIN, _value-returning_ and _void_; void functions return no value, while value-returning ones do. Functions always execute within their own local scope, and never have access to outside variables unless those variables are passed in to the function as _pointers_. If a variable is passed into a function as an argument, any edits made to the variable are only made to the local copy, and so the changes are not saved. This is the same as in C and, for the most part, Python.

Functions are defined using the `def` keyword, followed by the function type (either a variable type or `void`), followed by the function's name, parens containing any parameters (using the `alloc` keyword)

# Function Types

## Value-Returning Functions

Value-returning functions in SIN are _expressions_, and so they should not stand alone. As long as they return an appropriate type, they may be used as part of any expression or statement where an expression is appropriate. However, the parser does not check to see whether a standalone function call returns a value other than `void`, and so it is syntactically correct. As such, an error will not be generated, but the value returned may be overwritten in the instruction following the return.

### Syntax

Defining a value-returning function is a regular function definition, using the `def` keyword; the only difference is that the type of returned value follows. For example,
* `def int myFunc` will create a function named "myFunc" that returns a value of type `int`,
* `def string myFunc` will create a function named "myFunc" that returns a value of type `string`.

Calls to value-returning functions are also the same as for void functions, except they must be used as part of an expression, while void functions must stand alone. For example,
* `@print(@myFunc());` will print the value returned by `myFunc`,
* `let myStr = @myFunc();` will set the value of `myStr` equal to the value returned by `myFunc`.

### Implementation

Since value-returning functions are expressions, references to them in the code will be of type `ValueReturningFunctionCall`, a child class of `Expression`. Note, however, that the definition for a value-returning function is the same as for a void function _except_ that value-returning functions must include a `return` statement, while it is illegal to have a `return` statement inside a void function. Since value-returning functions are expressions, they _must_ be a part of an expression, and must _never_ stand alone; a standalone call to one will generate an error when the interpreter sees a return statement with nowhere to put the returned value.

## Void Functions

Void functions in SIN are _statements_, and so they must always stand alone.

### Syntax

Definitions for void functions are the same as for value-returning functions, except that instead of a typename following `def`, the keyword `void` is used. For example,
* `def void myFunc()` creates a void function called `myFunc`.

Calls for void functions are the same as for value-returning ones, except that they may never be part of an expression.

### Implementation

Since void functions are standalone functions, they are considered statements and therefore implemented as a child class of `Statement`.

# Function Parameters / Arguments

Function arguments are always passed by value and never by reference. The only case where this is not quite true is when pointers are passed to functions, in which case the function may behave as if it is a pass by reference, even though the pointer value (i.e. the address to which it points) is copied.

## Declaration

Declaring a function parameter is simple. Like all other variables, you must use the `alloc` keyword; this is because these variables are created in the function's local scope every time it is called, and then destroyed when the function returns to its caller. When a value is passed to the function, the appropriate assignments are made. Here are a few examples of declaring function arguments:
* `def int myFunc(alloc int myInt)`: creates a value-returning (int) function that takes one argument, an `int` called "myInt".
* `def void myFunc(alloc float myFloat)`: creates a void function that takes one argument, a `float` called "myFloat".

Remember that these allocations are made when the function is called and destroyed once it returns to its caller, and all variables within the function use the function's _local variable table_, and may only access variable tables outside its local table if those variables are passed to the function as arguments, and even then, it will only copy the value of the variable since arguments are not passed by reference.

## Arguments

When calling a function, its arguments must be specified. This is the same as in C or Python where the variables go in parens after the function's name. For example,
* `@print("Hello")` calls the `print` function and passes it the string literal `Hello` as an argument,
* `@myFunc(30)` calls `myFunc` and passes the int literal `30` as an argument.

Like C and Python, it is possible for a function to have _default arguments_. Default arguments must come after all others, and may only be followed by other default arguments (lest you get a compiler error). These arguments will be supplied to the appropriate variables _in the order they are supplied_; unlike Python, you may not specify which default parameter you are using by its name. The syntax for a default parameter is more or less equivalent to C/Python, wherein you have an initial value in the definition of the formal parameter:

* `def int some_function(alloc int my_arg: 0) { ... }` - this will make the argument `my_arg` a default argument, initialized with a value of 0 if no argument is supplied in the call. For example:
    * `@some_function()` will result in `my_arg = 0`, while
    * `@some_function(10)` will result in `my_arg = 10`