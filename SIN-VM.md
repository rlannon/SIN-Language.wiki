The SINVM class implements the virtual machine used by the SIN language to execute SIN Bytecode / compiled SIN. It is different from the [interpreter](Interpreter); while the pure interpreter goes statement by statement through the AST constructed by the Parser and executes them individually, the SIN VM relies on the [SIN Compiler](SIN-Compiler), which creates assembly language code for the VM based on the AST.

# Overview of the VM
The SIN VM is a register-based virtual machine based on the [MOS 6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) in both design and assembly syntax. An understanding of its inner workings is necessary in order to understand how the [SIN Compiler](Compiler) program works as well as how the generated code is executed.

## Word Size and Endianness
The ultimate goal is to allow the VM's word size to be set to 16, 32, or 64 bits at its initialization. However, the program does not currently support addressing of more than 2^16 addresses and uses `uint16_t` for all registers, meaning that only 16-bit mode is supported. Allowing 32- or 64-bit VM modes would necessitate more processor registers, but would also require that 16-bit programs be executable in such modes.
All memory is big-endian.

## Registers
The SIN VM has 8 registers, consisting of 4 general registers, the processor status register, the stack pointer, the call stack pointer, and the program counter.

### General registers
All general registers are capable of loading values (in at least 6 addressing modes), storing values in memory (in at least 5 addressing modes), using increment/decrement instructions to alter the value stored in them _(with the exception of the B register)_, comparing their values to another value (using at least 6 addressing modes), and transfering their values to/from the accumulator (note that the accumulator cannot transfer a value to itself).

#### A
The A register/Accumulator is the only register in the VM capable of interacting with the ALU. Addition and subtraction can be performed using the A register (with some other value; can use any addressing mode) as well as AND, OR, XOR, and bitshifting. The A register is the only one on which bitshifting can be done directly; this instruction is capable of taking the special value `A` (in addition to the various memory addressing modes).

#### B
The B register may be used as an argument for arithmetic instructions like `ADDCA` and `SUBCA`, but no `ADDCB` or `SUBCB` instructions currently exist.

#### X & Y
The X and Y registers are index registers allowing for memory address indexing, both direct and indirect.

### System Registers
#### STATUS
The STATUS register contains a number of flags to indicate the state of the processor or something about the results of the previous instruction. Its most common uses are in branching operations and signed arithmetic.

#### SP
The stack pointer (abbreviated SP) points to the next byte to which information will be written in the VM's stack. Whenever something is pushed to the stack, it is incremented; whenever something is popped, it is decremented. If the program attempts to increment or decrement the SP beyond its set limits, it results in an overflow/underflow (depending on the direction). The SIN VM's stack is _descending_, not _ascending_.

#### CALLSP
The call stack pointer (abbreviated CALLSP or CSP) is functionally the same as the SP, except that it points to the VM's call stack, not its general-purpose stack. The call stack is more protected than the general-purpose stack; it may only be modified by a handful of specific instructions, and any reads or writes to this area of memory outside of those instructions will generate a `SINSIGSEGV`.

#### PC
The program counter (abbreviated PC) points to the next byte in memory to be used by the CPU. This can point to an opcode at the start of every instruction execution, or an addressing mode or the bytes in a value (if the instruction requires either).

## Addressing Modes
The SIN VM supports the following addressing modes:

### Absolute - `$1234`
Absolute addressing directly addresses a value in memory *where the address supplied is the highest byte in the address*. In 16-bit mode, addressing location `$1234` would retrieve the 16-bit word in memory starting at location `$1234`, and as such would give the bytes at `$1234` and `$1235`.

### X-indexed - `$1234, X`
Takes the address given, adds the contents of register X to it, and accesses that address. For example, if the X register were loaded with the value `$0092`, and we wanted to access location `$2000, X`, it would access `$2092` (`$2000` + `$92` = `$2092`).

### Y-indexed - `$1234, Y`
Like X-indexed, except it uses the value in the Y register.

### Immediate - `#$1234`
Uses the immediate value supplied. Cannot be used for store instructions, as a value cannot be stored in another value. The pound sign prefixed to the value indicates immediate addressing.

### Indirect X-Indexed - `($1234, X)`
Indirect X-indexed addressing allows for something similar to the use of pointers. First, the VM gets the value at the address starting at the value supplied (in this example, get the value in `$1234` and `$1235`). Then, it goes to the address equal to that value, adds the contents of X to it, and finally returns that value. For example:
`$1234: $C0`
`$1235: $40`
`X: $13`
`($1234, X)` would first get the results in `$1234` and `$1235` (in 16-bit memory addresing), which is `$C040`. Then, it adds the X address to it, yielding `$C053`. Finally, we access the value starting at memory address `$C053`.

### Indirect Y-Indexed - `($1234, Y)`
Same as indirect x-indexed addressing, except it uses the Y register instead of the X register.

## Processor Signals
The SINVM may generate a handful of processor signals when it is executing programs. Some of these signals, such as `SINSIGFPE`, may be caught by a specially-designated handler function so that the error may be resolved; others, like `SINSIGSEGV`, may not be caught and will always result in program termination.

### The Signal Process
Signals are generated by the processor when something goes wrong--stack overflows, arithmetic errors, illegal instructions, bad SYSCALL arguments, etc.. When a signal is generated, the address of the offending instruction is pushed to the call stack such that the program may attempt to execute that instruction again if the signal is handled properly. The system then looks to its signal handling vector beginning at memory address `0xF000`. These vectors will be null pointers if there is no handler, but will be initialized to the appropriate error handling routine if one is found. If the reference is a null pointer, the system will exit; else, it will push all processor registers to the **call stack** using the `PRSR` instruction before jumping to the address indicated by the interrupt vector.

### Signals
The signals that may be generated by the processor, and their numerical representation, are:

#### `SINSIGRESET`
A processor **reset** signal; resets the system registers and deletes all dynamically-allocated memory. Its numerical constant is `0x09`. This signal **may not** be trapped.

#### `SINSIGFPE`
A **f**loating **p**oint **e**rror. This signal is generated for errors encountered in various arithmetical and logical instructions, and are not limited to the floating point. Its numerical constant is `0x0A`. This signal may be trapped.

#### `SINSIGSYS`
A **sys**call error signal; generated when an invalid argument is given for a SYSCALL instruction. Its numerical constant is `0x0B`. This signal may be trapped.

#### `SINSIGILL`
An **ill**egal instruction signal; generated when the processor encounters either an invalid opcode or an invalid addressing mode. Its numerical constant is `0x0C`. This signal may be trapped.

#### `SINSIGSTKFLT`
A **st**ac**k** **f**au**lt**; generated with stack over- and underflows. Its numerical constant is `0x0D`. This signal may be trapped.

#### `SINSIGSEGV`
A **seg**mentation **v**iolation. This signal is generated whenever an instruction attempts to access certain areas of memory. Dereferencing null pointers or attempting to directly access the call stack will cause a segmentation violation. Its numerical constant is `0x0E`. This signal **may not** be trapped.

#### `SINSIGKILL`
A **kill** signal; terminates the process and shuts down the VM. Its numerical constant is `0x0F`. This signal **may not** be trapped.