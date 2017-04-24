# Architecture Overview
![](http://people.umass.edu/youngkyunlee/alus.png)  
The PISA Pipeline contains 5 stages:
* Instruction Fetch (IF)
* Decode (DE)
* Execute (EX)
* Memory Access (MA)
* Write Back (WB).

The last three stages have 65 separate paths.  One path is called the Single Data Path (SDP).  The other 64 are the Multiple Data Paths (MDP).  Generally, non-vector instructions are handled by the SDP and vector instructions are handled by the MDP.  When doing long sequences of non-vector instructions, the MDP can be deactivated to save power.  Otherwise, all 65 paths advance in lockstep with each other.  This means that scalar and vector operations behave as though they are in one pipeline.

PISA abides by the Von Neumann architecture, so these instructions are stored in the same memory as the program's variable data is.  Registers and memory addresses both store 32 bits.  There are 16G addresses in memory, which requires 32bit addressing.

## Instruction Fetch
Gets an instruction from memory.  This instruction will be in machine code.  The address of the instruction to be loaded is in the program counter.

## Decode
Interpret each instruction and expand it into control values.  The way to interpret instructions is described in the Instruction Summary section.  Decode will decide if the instruction will use the SDP or the MDP.  This stage also has a counter to keep track of the number of cycles that have passed since it has seen a vector operation.  This is used to decide if multiple paths need to be turned on at this time.

## Execute
Responsible for basic arithmetic and logical operations.  Implemented as 65 ALUs in parallel.

## Memory Access
Reads or writes to program's variable data.  Note that under the hood, longer Execute-intensive, non-memory related operations may be completed in this stage.

## Write Back
Writes the data into the register file.  Instructions that permute vectors, such as ARR, ultimately happen here. 