Welcome to the SIN-Language wiki! This will serve as a reference both to the SIN language and to the code for its interpreter. "Sin" means "without" in Spanish; it is so named because if someone asked you about how useful it is, you would answer that it is without any real utility or purpose.

# The Language

## Features

SIN is a C-style language, deriving its features from C, C++, and Python, including inspirations from assembly language. Here are a few of the features of the language, _not all of which have been implemented_:
* Imperative, procedural language
* No main function (like Python)
* Type safety (like C/C++) _without_ implicit conversions
* Use of keywords
* Pointers
* * Multiple-reference pointers, which allow for somewhat of a generic type
* `raw` data type, allowing for functionality similar to C++'s `reinterpret_cast` as well as an easy way to manipulate binary data
* Inline assembly (if using the compiler for the SIN interpreter)

## Interpreted vs Compiled

Using this repo, you may both interpret SIN (using a program that executes each statement individually) or compile it into machine language for a virtual machine (more how like Java operates). Purely interpreted SIN does not support all the features that SIN compiled for the VM does, such as inline assembly.

# The Interpreter

The interpreter is comprised of three elements:
1. the [lexer](Lexer), implemented in the `Lexer` class, which takes an ASCII-encoded text file and creates a list of tokens from it;
2. the [parser](Parser), implemented in the `Parser` class (and using the `Statement` and `Expression` classes), which constructs an abstract syntax tree (AST, also called a parse tree) from the tokens list;
3. the [interpreter](Interpreter), which takes a `Statement` object from the AST one at a time and evaluates it.

Each of these will be evaluated in their own wiki pages.

# The Compiler

The compiler is still a work in progress, but uses the [SINVM class](SINVM), which implements a virtual machine that can run SIN Bytecode / compiled SIN. The VM can either run using [.sina](SINASM) files or [.sinc/.sml](Compiled-SIN) files.

The compiler works in 6 stages:
1. Like in Interpreted SIN, the `Lexer` creates a list of lexemes from an ASCII-encoded `.sin` file.
2. The `Parser` then constructs an AST based on the lexemes present.
3. The [`Compiler`](Compiler) then creates an assembly language file based on the AST produced by the parser.
4. The [`Assembler`](Assembler) converts the assembly instructions into an object file.
5. The [`Linker`](Linker) loads a series of object files and creates an executable file.
6. The executable file is loaded and the program is executed by the [SIN VM](SIN-VM).