# Instruction Summary
PISA is loosely based on the ARM ISA.  There are many similar commands between these two.

Group|Instruction | Symbol| #Operands  | Opcode
-----|------------|------ |-------|----------
Cond.| B| $ |1| 000000
Cond.|CMP| ==|2| 000001
Memory|CPY| = |2|000100
Memory|LOD| ->|2|000101
Memory|STO| <-|2|000110
Misc.|RVE| NONE|2| 001000
Misc.|WVE| NONE|2| 001001
Misc.|MVD| NONE|2| 001010
Misc.|MVU| NONE|2| 001011
Misc.|ARR| NONE |2| 001100
Misc.|SEQ| NONE|1| 001101
Arith.| ADD       | +| 2| 010000 
Arith.| ADDS      | +.| 2| 010001 
Arith.| ADC      | ++| 2|010010
Arith.| ADCS      | ++.| 2|010011
Arith.|SUB| -|2| 010100
Arith.|SUBS| -.|2| 010101
Arith.|SBC| --|2|010110
Arith.|SBCS| --.|2|010111
Arith.|MUL| *| 2|011000
Arith.|MULS| *.| 2|011001
Arith.|LMUL| **|2| 011010
Arith.|LMULS| **.|2| 011011
Arith.|DIV| /|2| 011100
Arith.|DIVS| /.|2| 011101
Arith.|LDIV| //|2| 011110
Arith.|LDIV| //.|2| 011111
Arith.|MOD| %|2|100000
Arith.|MODS| %.|2|100001
Shift|LSR| >>|2|101000
Shift|LSRS| >>.|2|101001
Shift|LSL| <<|2| 101010
Shift|LSLS| <<.|2| 101011
Shift|ROR| R>|2| 101100
Shift|RORS| R>.|2| 101101
Shift|ASR| A>| 2| 101110
Shift|ASRS| A>| 2| 101111
Logic|AND| &|2|110000
Logic|ANDS| &.|2|110001
Logic|NAND| !&|2| 110010
Logic|NANDS| !&.|2| 110011
Logic|OR| \||2|110100
Logic|ORS| \|.|2|110101.
Logic|NOR| !\||2| 110110
Logic|NORS| !\|.|2| 110111
Logic|XOR| ^|2|111000
Logic|XORS| ^.|2|111001
Logic|NOT| !|1| 111010
Logic|NOTS| !.|1| 111011

The presence of absence of the S suffix is also encoded in the opcode.

## Machine Code
  
31|30|29|28|27| 26| 25| 24| 23| 22| 21| 20| 19| 18| 17| 16| 15| 14| 13| 12| 11| 10| 09| 08| 07| 06| 05| 04| 03| 02| 01| 00 
---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---  
C | C |C  |C  | I | I | I | I |I | I| T | 1 | 1 | 1 | 1 | 1| 1| 1| 1 | 1| 1| 1 | 1 | 1 | 1 | 1 | 1 |2|2|2|2|2|2

31     28|
Condition|

Registers are encoded by their index.  For example, R6 would be represented as 00110 in machine code.  Vector indexes come in alphabetical order after the general registers.  Note that different behavior occurs when performing operations with vector registers as arguments.  Immediate values are stored directly.

You can determine the machine code format of an instruction based on the number of parameters it has.

### Single Argument
* 4-bit Condition Flags : An instruction will be skipped if its condition is not met.  See the Flag Registers section for more information.
* 6-bit Instruction Code : Specifies which instruction this is
* 1-bit Argument Immediate Flag : If 0, the argument is a register.  If 1, the argument is an immediate value.
* 21-bit Argument : Enough space to encode a register or a massive immediate value

### Two Arguments
* 4-bit Condition Flags : An instruction will be skipped if its condition is not met.  See the Flag Registers section for more information.
* 6-bit Instruction Code : Specifies which instruction this is
* 1-bit Large Argument Immediate Flag : If 0, the large argument is a register.  If 1, the large argument is an immediate value.
* 16-bit Large Argument : Enough space to encode a register or an immediate value
* 5-bit Small Argument : Enough space to encode a register

### Three Arguments
* 4-bit Condition Flags : An instruction will be skipped if its condition is not met.  See the Flag Registers section for more information.
* 6-bit Instruction Code : Specifies which instruction this is
* 1-bit Large Immediate Flag : If 0, the large argument is a register.  If 1, the large argument is an immediate value.
* 11-bit Large Field : Stores either a register location or an immediate value.
* 5-bit Middle Field : Enough space to encode a register 
* 5-bit Small Argument : Enough space to encode a register


