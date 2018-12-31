The SIN interpreter goes statement by statement through the abstract syntax tree (AST) constructed by the [Parser](Parser) and executes each one accordingly. Not all of SIN's functionality is available in purely-interpreted SIN (such as inline assembly, which is only available in compiled SIN).

# Using the Interpreter
There is only one public member function in the interpreter, `void interpretAST(StatementBlock AST)`, which takes a block of statements as a parameter and executes them. The class `StatementBlock` is defined in `Statement.h`, and contains a vector of `Statement`s. The `interpretAST` function then calls the Interpreter member function `executeBranch` and passes the AST and the Interpreter's global variable table to it.

## Methods

### `void executeBranch(StatementBlock prog, list<tuple<Type, string, string>>* vars_table)`
This function takes a StatementBlock to execute and a pointer to the symbol table to use in its execution (so that it can use local/global variables appropriately).
