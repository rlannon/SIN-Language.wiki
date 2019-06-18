# Integral Types Overview

## Types
SIN contains a handful of integral types that are available to programmers. They are:

* `bool` - a boolean value (`True` or `False`; like Python, case matters)
* `int` -  a signed integer.
* `float` - a floating-point decimal number
  * `half` - half-precision
  * `double` - double-precision
  * `triple` - triple-precision
  * `quad` - quadruple-precision
* `string` - a string of ASCII characters
* `ptr<type>` - a pointer to a specified type; you may have a pointer to a pointer
* `array<size, type>` - an array of a specified type of a specified size
* `raw<wordsize>` - a series of unformatted bytes of a given wordsize

## Modifiers
There are a number of keywords you can use in combination with various types to indicate something about the type. For example:

* `long` - causes an `int` to use twice as many words per use of `long`
* `short` - guarantees an `int` to only take up 16 bits on any given architecture
* `unsigned` - causes the numeric type to be unsigned
* `const` - the variable is a constant
* `static` - the variable is static
* `dynamic` - the variable is to be allocated on the heap

# Individual Type Information

SIN has two "classes" of integral types, _primary_ and _secondary_. Primary types are those which have no sub-type associated with them; for example, an `int` is simply an integer. Secondary types, on the other hand, always require a sub-type, that is, an additional type that is associated with it. For example, `ptr` is a secondary type because it always requires that you specify to what type the pointer is pointing; you must say `ptr<int>`, indicating that the type pointed to by the pointer is an `int`. The same principle applies to arrays.

## Primary Types

### Numeric Types

There are two numeric types in SIN; `int`, which stores integer numbers, and `float`, which stores decimal numbers.

#### `int`

The `int` type in SIN is guaranteed to be 16 bits at the minimum and is guaranteed to be in signed notation. A programmer can use `long` or `long long` to increase its size if such keywords are supported on the architecture. A programmer can also use `short` to write a 16-bit integer. The programmer may also use the `unsigned` keyword for integers which will not need to store negative values.

_Note: currently, the [SIN VM](SIN_VM) does not support use of the `long` or `short` keywords_.

#### `float`

The `float` type in SIN is used to store decimal numbers, and its size depends on the architecture. If `float` is the only floating-point type supported _and_ if the target architecture is 16-bit, `float`s are allowed to be half-precision (16 bits wide); otherwise, it must be single-precision (32 bits). The following additional floating point types may be supported, but are not required:
* `half` - a half-precision floating point number (16 bits)
* `double` - a double-precision floating point number (64 bits)
* `triple` - a triple-precision floating point number (128 bits)
* `quad` - a quadruple-precision floating point number (256 bits)

_Note: the SIN VM currently does not support floating point numbers, but will in the future_.

### Non-numeric Primary Types

There are three other primary types which are not numeric; `bool`, `raw`, and `string`.

#### `bool`

Simply `True` or `False`, the bool type takes up one word, but may be represented in a single bit. The `bool` type can easily be stored in other integral types, and vice versa. The scheme is simple:
* All non-zero numbers evaluate to `True`; 0 evaluates to `False`
* Empty strings evaluate to `False`, all strings with lengths of 1 or longer evaluate to `True`
* Any `raw` value with a value other than `0x0000` evaluates to `True`
* A null pointer evaluates to `False`; all others are `True`
* An array of size 0 evaluates to `False`

#### `raw`

The `raw` type is simply an unformatted piece of binary data; any data may be copied into a `raw` and data may be copied from `raw` into any other type.

#### `string`

The `string` type is a series of characters of a length specified by the string allocator word; unlike C-strings, they are not null-terminated. Strings in SIN, unless they are `const`-qualified, are _always_ dynamically-allocated, though the pointer to the string may be allocated either statically or automatically. `string` is unique in that it is a pointer to a location in the heap, but it may not be treated as such. The memory location in the heap referenced by the string is a single word that stores the string length followed by the bytes of the string.

## Secondary Types

### Pointers

Pointers in SIN may point to _any type_, even pointers. Using double-reference pointers allows for faux-dynamic-typing; you may return a `ptr<ptr>` to a function, and dereferencing that pointer twice could yield data of any type. Pointers must always have a secondary type, indicated in the angle brackets. When pointers _are_ the secondary type, they do not use the angle brackets to indicate a "tertiary type". While double pointers are allowed in SIN, they are not particularly useful, as the compiler will not keep track of the pointer references and will throw errors if they are doubly-dereferenced in an assignment because the types will not match. For example, the following code will create a compiler error:

```
alloc int i;
alloc ptr<int> p: $i;
alloc ptr<ptr> p2: $p;
let **p2 = 30;
```

In this example, even though `**p2` will be a `int`, the compiler does not know that--it just sees a `ptr`--and so it will generate an error, because `ptr` and `int` are not compatible.

### Arrays

Arrays in SIN are of a given size (i.e. number of elements) and are homogeneous; both of these elements are indicated in the angle brackets. For example, if you have an array `myArray` which can contain 10 integers, you would allocate it like so:

`alloc array<10, int> myArray;`

Arrays subtypes may *not* include other arrays, but it may contain pointers to them.