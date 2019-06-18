SINASM is the assembly language for the SIN Virtual Machine. It is to be produced by the SIN Compiler from an abstract syntax tree (AST). This page will serve as a reference to the assembly language; more detailed information on the function of the virtual machine can be found on the [SIN VM](SIN-VM) page.

# Overview

SINASM borrows heavily from the [6502 assembly language](https://en.wikipedia.org/wiki/MOS_Technology_6502) in syntax as the SIN VM borrows from it in architecture. However, the mnemonics tend to be slightly different from their 6502 counterparts.

Instructions are always at least 1 byte wide (as opcodes are 1 byte). Some instructions do not require any operands, but many do; if it does, it will have at least one byte following the opcode containing the addressing mode. Most instructions requiring an addressing mode will also require an additional operand _not contained within the addressing mode_ (the `A` operand uses its own addressing mode, and as such does not require further operands); depending on the word size of the machine, this will be either 2, 4, or 8 bytes.

All of the mnemonics and their opcodes can be found in `OpcodeConstants.h`. Further, all standalone opcodes can be found in `Assembler.h`.

# Types of Instructions

The instructions for SIN ASM are divided into a few differet classes:

## Assembler Directives
Assembler directives allow a programmer to specify something to the assembler or the [linker](Linker) through things like including data files, reserving static memory, or defining constants. All assembler directives are prefixed with `@`. Possible assembler directives are:
* `@db` - defines a constant; can be a number or ASCII-encoded text. If the assembler can use C++'s `std::stoi` to turn the string into a number, it will; otherwise, it will save the data as ASCII text. Syntax is `db name (data)`.
* `@rs` - reserves a word in memory. This allows for the reservation of variables without needing to know the memory map of the machine. It also helps to avoid memory collisions, as the memory addresses for the macros will be determined at link time.
* `@incasm` - specifies that a SIN assembly or object file is to be included in the program.
* `@incbin` - includes a binary file, inserting its data wherever the directive is used. This is typically done to include data under a label.

## General Instructions
There are two "general" instructions:
* `NOOP` - no operation; advances the program counter by 1.
* `HALT` - stops the program. This can also be achieved through the use of the `SYSCALL` instruction.

## Register Instructions
There are a few classes of instructions that operate on the VM registers:

### Load/Store Instructions
These are necessary for the manipulation of data within the VM.
* `LOADr1` - loads the register with a value
* `STOREr1` - stores the value in the register at the specified location in memory

### Increment/Decrement
You can increment and decrement the values in A, X, and Y with instructions:
* `INCr1` - increments the value in R1 by 1 (e.g., `INCA` (INCrement A))
* `DECr1` - decrements the value in R1 by 1 (e.g., `DECY` (DECrement Y))

### Transfer Instructions
These allow values to be transferred between A and any other register. The syntax is:

`Tr1r2` - transfer the value of R1 to R2 (e.g., `TASP` (Transfer A to the Stack Pointer) or `TXA` (Transfer X to A))

### Status Register Instructions
The status register is a special register that is most often manipulated indirectly by results of other instructions. However, the register's carry flag can be set or cleared manually:
* `CLC` - clears the carry flag
* `SEC` - sets the carry flag

## The Stack
The next byte to be written to in the VM's stack is held by the Stack Pointer. It is separate from the Call Stack and the Call Stack Pointer, which only contain addresses for control flow purposes. The stack has two principal instructions:
* `PHA` (PusH A) - pushes the current value of the A register onto the stack and advances the SP by one word
* `PLA` (PuLl A) - pulls the value last pushed onto the stack to the A register, decrementing the SP by one word

## ALU Instructions

### Arithmetic and Logic
The ALU instructions always use the A register (or "accumulator") as both the left operand and the result destination.
* `ADDCA` - ADD with Carry on A; adds the supplied value to the value in the A register, storing the result in A
* `SUBCA` - SUBtract with Carry on A; subtracts the supplied value from the A register, storing the result in A
* `ANDA` - bitwise-AND on A and another value, storing the result in A
* `ORA` - bitwise-OR on A and another value, storing the result in A
* `XORA` - bitwise-XOR on A and another value, storing the result in A

### Bit Shifts
Bit shifts can be performed on either a memory location or in the A register; they can use the special operand `A` (e.g., `LSR $1234` or `ROL A`). There are two types of shifts:
* _Logical Shifts_ (`LSL/LSR`): These shift in 0 and shift the last bit into the carry bit of the STATUS register.
* _Rotations_ (`ROL/ROR`): These shift the carry bit in and shift the last bit into the carry bit.

## Comparatives
Compares some register value with some other value; can use any addressing mode except for A-operand addressing. Syntax is:

`CMPr1 value` - to compare `r1` with a value. The result of the values will set flags in the status register according to whether the register value is equal to, greater than, or less than the supplied value. For example:

`CMPA #$1234` will compare the value in A to $1234;
`CMPB $02C3` will compare the value in B to the value at address $02C3

## Control Flow Instructions
The simplest control flow instruction is the unconditional jump:
* `JMP value` - sets the program counter equal to the supplied value minus one; at the end of the cycle, the PC will be incremented and the next instruction loaded will be the one located at the supplied byte.

### Conditional Jumps
There are a few different conditional branches that will jump to a new memory location based on the status of certain bits in the STATUS register:
* `BRNE` - jumps to the location if the `Z` flag is clear. The `Z` flag is set when two values in a compare instruction are equal.
* `BREQ` - jumps to the location if the `Z` flag is set.
* `BRGT` - jumps to the location if the `C` flag is set. The `C` flag is set when the register value in a compare instruction is greater than the supplied value.
* `BRLT` - jumps to the location if the `C` flag is clear.

### Subroutines
Subroutines utilize the call stack to keep track of where to return when they are done. The call stack is managed automatically, and having a separate call stack allows the regular stack to be used for function arguments.
* `JSR` (Jump to SubRoutine) - pushes the return address on the call stack and executes a `JMP` instruction to the location of the subroutine.
* `RTS` (ReTurn from Subroutine) - pulls a word off of the call stack and executes a `JMP` instruction to that location.

## Host System Interaction
Despite having the capabilities of a processor, the VM by itself cannot do much unless you are monitoring its internal states within a debugger. As such, an instruction exists to allow the VM access to the host machine. This is the `SYSCALL` instruction, and will perform different functions based on the value supplied to it.

`SYSCALL` always requires a value; this can be immediate or retrieved from a memory location. The value supplied to the instruction determines the operation it performs.

With `SYSCALL` instructions, the most commonly used register is B, but A, X, and Y are also used. The order of precedence for register use in `SYSCALL` is B, A, Y, X.

### Standard Input
`SYSCALL` is capable of reading from the standard input as well as writing to the standard output and standard error channel. Here are the codes used:

#### Read Value
`SYSCALL #$13` will execute a read from the standard input; if there is any ASCII text, it will format everything as a series of ASCII-encoded bytes; if it is only numbers, it will convert the read value into a series of big-endian bytes to represent it. The data will be saved in the buffer whose memory location begins at the value in the B register. For example:

`  LOADB #$02C0`
`  SYSCALL #$13`

Will read keyboard data and save it into the buffer starting at memory location `$02C0`.

#### Output Value
There are two codes that can be used for standard output, each one indicating the output format:
* `#$14` - Output ASCII-formatted bytes
* `#$15` - Print out unformatted hexadecimal numbers
Starting at address B, will output _n_ bytes (where _n_ is the value stored in the A register) to the standard output. The format specifier will indicate whether this should be formatted in ASCII or print hex values.

