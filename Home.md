Welcome to the SIN-Language wiki! This will serve as a reference both to the SIN language and as documentation for the code in this repository. "Sin" means "without" in Spanish; it is so named because if someone asked you about the language, you would reply that it is without any real utility or purpose. It is not meant to be a particularly efficient or beautiful language because in reality, its express purpose is educational; the point of the project is to learn how parsers, compilers, assemblers, virtual machines, linkers, etc. work firsthand.

# The Language

## Features

SIN is a C-style language, deriving its features from C, C++, and Python, including inspirations from assembly language. Here are a few of the features of the language, _not all of which have been implemented_:
* Imperative, procedural language
* No main function (like Python)
* Type safety (like C/C++)
* No implicit type conversions
* Pointers

# The Toolchain

The toolchain is still a work in progress, and contains no optimizations in code generation. The toolchain targets the [SIN Virtual Machine](SINVM), a 16-bit VM that runs SIN bytecode. It does not currently support any other architectures, though support for x86 is planned.

1. The [`Lexer`](Lexer) creates a list of lexemes from an ASCII-encoded `.sin` file, and the [`Parser`](Parser) constructs an AST based on the lexemes present.
2. The [`Compiler`](Compiler) then creates an assembly language file based on the AST produced by the parser.
3. The [`Assembler`](Assembler) converts the assembly instructions into an object file, generating the appropriate opcodes and their arguments alongside data and relocation tables.
4. The [`Linker`](Linker) loads a series of object files and creates an executable file (in the [`SML file format`](SML-Format)) from them.
5. The executable file is loaded and the program is executed by the [SIN VM](SIN-VM).