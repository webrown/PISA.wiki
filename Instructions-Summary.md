# Instruction Summary
PISA is loosely based on the ARM ISA.  There are many similar commands between these two.

## Instruction Classes
Assembly instructions are broken down into classes:

### Arithmetic & Logical

* ADD
* SUB
* MUL
* DIV
* MOD
* LMUL
* LDIV
* LSR
* LSL
* ROR
* RRX
* AND
* OR
* XOR
* NAND
* NOR
* NOT
* CMP
* TST ???

### Conditional
* B
* BL


### Memory
* CPY
* LOD
* STO
* RVE
* WVE



### Miscellaneous
* ARR
* MVD
* MVU
* SEQ

## Machine Code
All instructions run on roughly the same format when translated to machine code.  Fields are in this order:
* 5-bit Instruction Code : Specifies which instruction this is
* 4-bit Condition Flags : An instruction will be skipped if its condition is not met.  See the Flag Registers section for more information.
* 1-bit Large Argument Immediate Flag : If 0, the large argument is a register.  If 1, the large argument is an immediate value.
* 16-bit Large Argument : Enough space to encode a register or an immediate value
* 6-bit Small Argument : Enough space to encode a register

Registers are encoded by their index.  For example, R6 would be represented as 00110 in machine code.  Note that different behavior occurs when performing operations with vector registers as arguments.  Immediate values are stored directly.

Although arguments always appear in a consistent order in machine code, some instructions will have the second argument in assembly as the small argument in machine code.  TODO : Example of this.

RVE and WVE slightly deviate from this model because they have 3 arguments.  To handle this, the large argument is split into the following:
* 6-bit Vector Field : Expected to be VA, VB, VC, or VD.
* 10-bit Index Field : Stores either a register location or an immediate value.

For these, the Large Argument Immediate Flag determines if the Index Field is an immediate or not.