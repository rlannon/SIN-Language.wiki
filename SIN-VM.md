The SINVM class implements the virtual machine used by the SIN language to execute SIN Bytecode / compiled SIN. It is different from the [interpreter](Interpreter); while the pure interpreter goes statement by statement through the AST constructed by the Parser and executes them individually, the SIN VM relies on the [SIN Compiler](SIN-Compiler), which creates assembly language code for the VM based on the AST.

# Overview of the VM
The SIN VM is a register-based virtual machine based on the [MOS 6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) in both design and assembly syntax. An understanding of its inner workings is necessary in order to understand how the [SIN Compiler](Compiler) program works as well as how the generated code is executed.

## Word Size and Endianness
The word size of the SIN VM can be set to 16, 32, or 64 bits at initialization. However, currently, the program does not support addressing of more than 2^16 addresses and uses `int` for all registers, meaning that currently, only 16-bit mode is supported. However, the ability to save 64 bit data into memory is supported.
All memory is big-endian.

## Registers
The SIN VM has 7 registers, consisting of 4 general registers, the STATUS register, the stack pointer, and the program counter.

### General registers
All general registers are capable of loading values (in at least 6 addressing modes), storing values in memory (in at least 5 addressing modes), using increment/decrement instructions to alter the value stored in them _(with the exception of the B register)_, comparing their values to another value (using at least 6 addressing modes), and transfering their values to/from the accumulator (note that the accumulator cannot transfer a value to itself).

#### A
The A register/Accumulator is the only register in the VM capable of interacting with the ALU. Addition and subtraction can be performed using the A register (with some other value; can use any addressing mode) as well as AND, OR, XOR, and bitshifting. The A register is the only one on which bitshifting can be done directly; this instruction is capable of taking the special value `A` (in addition to the various memory addressing modes).

#### B
The B register is most often used for the `SYSCALL` instruction, as it is used as a pointer for the address to be used (when one is necessary). It is the only register not capable of making use of the increment and decrement instructions.

#### X & Y
The X and Y registers are index registers allowing for memory address indexing, both direct and indirect.

### System Registers
#### STATUS
The STATUS register contains a number of flags to indicate the state of the processor or something about the results of the previous instruction. Its most common uses are in branching operations and signed arithmetic.

#### SP
The stack pointer (abbreviated SP) points to the next byte to which information will be written in the VM's stack. Whenever something is pushed to the stack, it is incremented; whenever something is popped, it is decremented. If the program attempts to increment or decrement the SP beyond its set limits, it results in an overflow/underflow (depending on the direction). The SIN VM's stack is _descending_, not _ascending_.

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

# VM Members, Methods, and Use

## Constructor
The constructor for an instance of SINVM requires either a SIN bytecode/compiled SIN file (`.sinc` file) or an `Assembler` object. If a `.sinc` file is given, the instructions within will be loaded into the object's memory table, and the start address set accordingly. If an Assembler object is given, it will use the opcodes produced by the assembler and load those into memory, and set the start address accordingly.

## Entry Function
The only public function in the SINVM class are `run_program()`, which executes the instructions loaded in memory, starting at the memory addres contained in `size_t program_start_address`. The function loads the opcode at the address of the program counter (note: instructions are only 1 byte) and executes it. After the execution is done, it increments the program counter and repeats, unless a HALT instruction was encountered, in which case it will exit.

There is one other function in the class right now, which only exists to print the values of various VM elements to the screen in order to asses whether it executed correctly.

## Execute Instruction
The `execute_instruction(int opcode)` method will execute the defined behavior for the given opcode (unless it is invalid, of course). Essentially, the method is one large `switch` statement where each opcode is a different case. Some cases will call other functions, while some are small and simple enough that the code is embedded in this method. Whenever an instruction requires more than just the opcode, the program counter will be incremented according to what is necessary for that instruction. For example, a store instruction will require at least 4 bytes (1 for the opcode, 1 for the addressing mode, at least 2 for the address), while an increment instruction only requires 1 (the opcode).

## Loading Values
There are three different functions for loading values, each serving a very different purpose.

### `int get_data_of_wordsize()`
This method is used in retrieving the value supplied for an instruction. For example, the instruction `LOADA #$0123` would utilize this function in order to retrieve the immediate value after reading the addressing mode for the function. This function is to be used *after* incrementing the program counter to point to the first byte of the value. After that, it will increment itself as is necessary. It reads the appropriate amount of values based on the VM's `_WORDSIZE` member, and loads the appropriate amount of bytes, returning them as an integer.

### `int get_data_from_memory(int address)`
This method will retrieve the data starting at a given byte in memory and return it as an integer. It does not rely on the program counter and does not take the addressing mode into consideration. It constructs the value in memory by reading a value, adding it to the value to return, and shifting the value to return left 8 bits. It does this once for every byte in the word size _minus one_; on the last time, it adds the byte in memory without shifting any bits, as shifting bits the last time would result in a least significant byte of 0, which we don't want.

### `void execute_load(int* reg_target)`
This method executes a load instruction, storing the value at the integer pointed to `reg_target`. Note this will be updated to return an integer instead of using a pointer. This method requires the program counter as it takes the addressing mode into consideration. However, it uses `get_data_from_memory` to ultimately fetch the data it needs, if it is not loading an address with an immediate value.
