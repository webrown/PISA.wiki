#Architecture Overview
The PISA Pipeline contains 5 stages:
* Instruction Fetch (IF)
* Decode (DE)
* Execute (EX)
* Memory Access (MA)
* Write Back (WB).

The last three stages have 64 separate paths, indexed 0 to 63.  This allows PISA to be used for vector calculations.  However, paths 1 to 63 can be turned off while performing non-vector computations to save power.

## Instruction Fetch
Gets a 32-bit (1 word) instruction from instruction memory.  This instruction will be in machine code.  PISA abides by the Von Neumann architecture, so these instructions are stored in the same memory as the program's variable data is.  The address of the instruction to be loaded is in the program counter.

## Decode
Interpret each instruction and expand it into control values.  The way to interpret instructions is described in the Instruction Summary section.  This stage also has a counter to keep track of the number of cycles that have passed since it has seen a vector operation.  This is used to decide if multiple paths need to be turned on at this time.

## Execute
Responsible for basic arithmetic and logical operations.  Implemented as 64 ALUs in parallel.

## Memory Access
Reads or writes to program's variable data.  Every address is one 32-bit word.  There are 4G addresses of memory, one word being stored at each address.

## Write Back
Writes the data into the register file.  Instructions that permute vectors, such as ARR, ultimately happen here. 