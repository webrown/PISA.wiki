#Arithmetic Instructions 
##ADD(+) and SUB(-) Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: ADD(+) or SUB(-)
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination   
* Vs: source vector  
* Vd: destination vector
* \#immd: immediate with 12 bits  

###Operation
Add or subtract source from destination and save to destination. 

###Restrictions  
###Condition Flags  
###Examples
    ADD R1 R2 ; R2 = R1 + R2
    + R1 R2 ; R2 = R1 + R2
    SUB R2 VA ; for each element in VA, subtract R2 from it and store back
    - #0x01 R1; R1 = R1 - 1

##ADC(++) and SBC(--) Instructions
###Syntax
_op{S}{cond} Rs Rd1 Rd2_  
_op{S}{cond} #imm12 Rd1 Rd2 _  
_op{S}{cond} Rs Vd1 Vd2 _  
_op{S}{cond} #imm12 Vd1 Vd2 _  
_op{S}{cond} Vs Vd1 Vd2_  

**where:**  
* op: ADC(++) or SBC(--)
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd1 : destination register 1   
* Rd2 : destination register 2   
* Vs: source vector  
* Vd1: destination vector 1  
* Vd2: destination vector 2 
* \#immd: immediate with 12 bits  

###Operation
Add or subtract source from destination and save to destination. If there is any carry from underflow or overflow, then destination 2 will be set as #0x00000001 for ADC and 0xffffffff for SBC operation.

###Restrictions  
###Condition Flags  
###Examples
    ADC R1 R2 R3; R2 = R1 + R2
    + R1 R2 ; R2 = R1 + R2
    SUB R2 VA ; for each element in VA, subtract R2 from it and store back
    - #0x01 R1; R1 = R1 - 1

##MUL, DIV and MOD Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: MUL, DIV or MOD  
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector   
* Vd: destination vector  
* \#immd: immediate with 12 bits  

###Operation
Multiply, divide or modulo source from destination and save to destination.  
For MUL and DIV, only last 32 bits will be saved. (If you want to save it as 64 bits, use LDIV or LMUL)
 
###Restrictions  
###Condition Flags  
###Examples


##LMUL or LDIV Instructions
###Syntax
_op{S}{cond} Rs Rd1 Rd2_  
_op{S}{cond} #imm12 Rd1 Rd2_  
_op{S}{cond} Rs Vd1 Vd2_  
_op{S}{cond} #imm12 Vd1 Vd2_  
_op{S}{cond} Vs Vd1 Vd2_  

**where:**  
* op: LMUL or LDIV    
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd1: destination register1 
* Rd2: destination register2 
* Vs: source vector  
* Vd1: destination vector  
* Vd2: destination vector2  
* \#immd: immediate with 12 bits  

###Operation
Long Multiply, long divide source from destination and save to first 32 bits of most significant bits to destination1 and save rest of bits to destination2.
If you want to save it as 32 bits, use DIV or MUL
 
###Restrictions  
###Condition Flags  
###Examples

***  

#Shift Instructions 
##LSR, LSL, ROR and ASR Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: ASR, LSR, LSL or ROR
  + ASR: arithmetic shift right
  + LSR: logical shift right
  + LSL: logical shift left
  + ROR: rotate right
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#immd: immediate with 12 bits  

###Operation
shift destination left or right by source and save to destination. 

###Restrictions  
###Condition Flags  
###Examples
    CPY 0xFFFF R5 ; Fill lower 16 bits of R5 with 1s.
    CPY 0xFFFFFFFF R6
    LSL 0x10 R5 ; Now R5 has 1s in only the 16 upper bits.
    OR R5 R6 ; Now R5 is completely filled with 1s.


***  

#Bitwise Instructions 
##AND, OR, XOR, NAND or NOR Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: AND, OR, XOR, NAND or NOR
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#immd: immediate with 12 bits  

###Operation
Bitwise operation(and, or, xor, nand, nor) source and destination and save to destination. 

###Restrictions  
###Condition Flags  
###Examples

##NOT Instructions
###Syntax
_op{S}{cond} Rs Rd_   
_op{S}{cond} Rs Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: NOT
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  

###Operation
Bitwise operation(not) source and save to destination. 

###Restrictions  
###Condition Flags  
###Examples

***  

#Compare Instruction
##CMP Instruction
###Syntax
_op{S}{cond} Rs1 Rs2_  
_op{S}{cond} #imm12 Rs1_  
_op{S}{cond} Rs1 Vs1_  
_op{S}{cond} #imm12 Vs1_  
_op{S}{cond} Vs1 Vs2_  

**where:**  
* op: CMP
* S: an optional suffix  
* cond: an optional condition  
* Rs1: source register 1 
* Rs2: destination register 2
* Vs1: source vector 1 
* Vs2: destination vector 2
* \#immd: immediate with 12 bits  

###Operation
Compare source and destination and change the status flag accordingly.

###Restrictions  
###Condition Flags  
###Examples
