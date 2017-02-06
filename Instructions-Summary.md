# Instruction Summary
PISA is loosely based on the ARM ISA.  There are many similar commands between these two.

Group|Instruction | Symbol| #Operands  | Opcode
-----|------------|------ |-------|----------
Arith.| ADD       | +| 2| 000001
Arith.| ADC      | ++| 2|000001
Arith.|SUB| -|2|000000
Arith.|SBC| --|2|000000
Arith.|MUL| *| 2|
Arith.|LMUL| **|2|
Arith.|DIV| /|2|
Arith.|LDIV| //|2|
Arith.|MOD| %|2|
Shift|LSR| >>|2|
Shift|LSL| <<|2|
Shift|ROR| R>|2|
Shift|ASR| A>| 2|
Logic|AND| &|2|
Logic|OR| \||2|
Logic|XOR| ^|2|
Logic|NAND| !&|2|
Logic|NOR| !\||2|
Logic|NOT| !|1|
Cond.|CMP| ==|2|
Cond.| B| $ |1|
Memory|CPY| = |2|
Memory|LOD| ->|2|
Memory|STO| <-|2|
Misc.|RVE| NONE|2|
Misc.|WVE| NONE|2|
Misc.|ARR| NONE |2|
Misc.|MVD| NONE|2|
Misc.|MVU| NONE|2|
Misc.|SEQ| NONE|1|

## Machine Code
All instructions run on roughly the same format when translated to machine code.  Fields are in this order:
* 5-bit Instruction Code : Specifies which instruction this is
* 4-bit Condition Flags : An instruction will be skipped if its condition is not met.  See the Flag Registers section for more information.
* 1-bit Large Argument Immediate Flag : If 0, the large argument is a register.  If 1, the large argument is an immediate value.
* 16-bit Large Argument : Enough space to encode a register or an immediate value
* 6-bit Small Argument : Enough space to encode a register

Registers are encoded by their index.  For example, R6 would be represented as 00110 in machine code.  Note that different behavior occurs when performing operations with vector registers as arguments.  Immediate values are stored directly.

RVE and WVE slightly deviate from this model because they have 3 arguments.  To handle this, the large argument is split into the following:
* 6-bit Vector Field : Expected to be VA, VB, VC, or VD.
* 10-bit Index Field : Stores either a register location or an immediate value.

For these, the Large Argument Immediate Flag determines if the Index Field is an immediate or not.