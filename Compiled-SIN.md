Compiled SIN is a generic term referring to any of the SIN file formats that are not `.sin`; all of these formats can be created from a single (or multiple) `.sin` files, and each serve a specific purpose, and are all important in the compilation/execution process.

# Formats

There are 3 formats that fall under the term "Compiled SIN":
1. SIN ASM (`.sina`) files, or files in the SIN VM assembly language
2. SIN Object files (`.sinc`), files created by the assembler to be passed on to the linker
3. SIN Executable files (`.sml`), files that are directly executable by the VM, as they are written in its machine language

Note that the assembler can produce `.sml` files, not just `.sinc` files, but such programs must have _absolutely no external dependencies_. If any are found, it will throw exceptions.

Each file format serves a different purpose and is structured differently. Here are descriptions of each of the file formats listed above in more detail.

## SIN Assembly file (`.sina`)
SIN Assembly files (`.sina`) are files in the SIN Virtual Machine's assembly language and are produced by the compiler. These can be included in `.sin` and `.sina` files. They are not directly executable, but the assembler can produce `.sinc` and `.sml` files, which are directly executable, from SIN ASM files. These contain opcodes, labels, macros, and comments. The compiler will produce all of these things automatically from a `.sin` file.

## SIN object file (`.sinc`)
SIN object files are produced by the compiler and assembler to be used with the linker in the creation of a binary executable. They are produced by the assembler and contain the binary program data along with file and program headers containing descriptive information and the file's symbol table. The format allows for file static linking (the formats/programs currently do not support dynamic linking). Because these files retain symbol information, they can be disassembled into their original form, or something close to it (without comments, of course).

## SIN VM Executable file (`.sml`)
Executable files for the [SIN Virtual Machine](SIN-VM) (.sml, for "SIN Machine Language file") are similar to SIN object files in that they contain binary executable code for the SIN VM. Unlike SIN object files, however, they do _not_ contain any header or symbol information, and contain _only_ executable code. As such, they are smaller than .sinc files and can be loaded directly into the VM's memory without any need for any sort of conversion or analysis. These files, however, cannot be disassembled back into their original state (or anything close to it); they can be disassembled into a single SIN ASM file, but all label information will be lost upon linking object files together, and as such the disassembled code will look nothing like the original code that created it.

# Creation
Compiled SIN files are created by three different programs:
* The [compiler](SIN-Compiler) creates `.sina` files from `.sin` files
* The [assembler](SIN-Assembler) creates `.sinc` files from `.sina` files (note the assembler can also create `.sml` files directly if no linking is necessary, i.e. all of the code is contained within one file)
* The [linker](SIN-Linker) creates `.sml` files from `.sinc` files
