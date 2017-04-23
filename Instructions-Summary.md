# Instruction Summary
PISA is loosely based on the ARM ISA.  There are many similar commands between these two.  

WANRING:  
-Symbol format is currently unimplemented.  
-Any S instruction(ADDS, MULS...) is not implemented.  

Group|Instruction | Symbol| #Operands  | Opcode
-----|------------|------ |-------|----------
Cond.| B| NONE |1| 000000
Cond.| BL| NONE |1| 000001
NOP. | NOP |NONE | ?| 000010
Cond.|CMP| ==|2| 000011
Memory|CPY| = |2|000100
Memory|LOD| ->|2|000101
Memory|STO| <-|2|000110
Misc.|RVE| NONE|3| 001000
Misc.|WVE| NONE|3| 001001
Misc.|MVD| NONE|2| 001010
Misc.|MVU| NONE|2| 001011
Misc.|ARR| NONE |2| 001100
Misc.|SEQ| NONE|1| 001101
Misc. |SOE| NONE|2| 001110
Misc. |MOE| NONE|2| 001111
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
Shift|ASL| R>|2| 101100
Shift|ASLS| R>.|2| 101101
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
Casting |TOI | i | 2| 111100
Casting |TOF | f | 2| 111101


The presence of absence of the S suffix is also encoded in the opcode.

## Machine Code
![](http://people.umass.edu/youngkyunlee/pic3.png)  

###Notation:
Condition: flags that will decide whether the instruction will be processed in runtime.(Ex. LE, GT, NZ).
S: If S bit is set(=1), then the operation will affect conditional flag.
Opcode: see above.
L: the type of operand. If L = 0, then the type of operand is 16 bits immediate. If L = 1, the type will be either vector line or register.
Operand #1: Depending on context, operand #1 can be either register, 16 bits immediate, or vector line.
Operand #2: Operand #2 is either register or a vectorline.

###Register:
Registers are encoded by their index. For example, R6 would be represented as 00110 in machine code.  Vector indexes come in the order V0, V1, V2, V3, V4, V5, and V6 after the general registers.  Note that different behavior occurs when performing operations with vector registers as arguments. Immediate values are stored directly in the instruction (Check Operand #1).

###Instruction type:
The behavior of most instructions will be decided based on the registers involved.  For example, addition is scalar when the parameters are R2 and R3 and addition is vector when the parameters are V1 and V2.  Many instructions become no-ops if an unexpected register is used as a parameter.  This is described on an instruction-by-instruction basis.