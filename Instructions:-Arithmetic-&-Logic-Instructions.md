# Arithmetic Instructions 
## ADD(+) and SUB(-) Instructions
### Syntax
_{cond} op{S} Rs Rd_  
_{cond} op{S} #imm16 Rd_  
_{cond} op{S} Rs Vd_  
_{cond} op{S} #imm16 Vd_  
_{cond} op{S} Vs Vd_  

**where:**  
* op: ADD(+) or SUB(-)
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination   
* Vs: source vector  
* Vd: destination vector
* \#imm16: immediate with 16 bits  

### Operation
Add or subtract source from destination and save to destination. 
### Restrictions  
### Condition Flags  
### Examples
    ADD R1 R2  ; R2 = R1 + R2
    + R1 R2    ; R2 = R1 + R2
    SUB R2 V0  ; for each element in V0, subtract R2 from it and store back
    - #0x01 R1 ; R1 = R1 - 1

## ADC(++) and SBC(--) Instructions
### Syntax
_{cond} op{S} Rd1 Rd2_   
_{cond} op{S} Vd1 Vd2_  

**where:**  
* op: ADC(++) or SBC(--)
* S: an optional suffix  
* cond: an optional condition  
* Rd1 : destination register 1   
* Rd2 : destination register 2   
* Vd1: destination vector 1  
* Vd2: destination vector 2 

### Operation
The purpose of this operation is to more elegantly support addition greater than 32 bits.  Add or subtract destination1 from destination2 and save to destination2. If there is underflow or overflow, then destination 1 will be set as #0x00000001 for ADC and 0x80000000 for SBC operation.  If not destination 1 is set to #x00000000 or 0xffffffff.  The result in the source register can be used as a carry in to another addition.

### Restrictions  
This instruction is a no-op if the source or destination is a float and the other is an integer.
### Condition Flags  
It will set group E, C, S and O.
### Condition Flags  
### Examples
    ADC R1 R2   ; R1:R2 = R1 + R2
    + V1 V2     ; for i in range(0, 64): R1i: R2i = R2i + R1i
    SUB V2 V1   ; for i in range(0, 64): R2i: R1i = R1i - R2i
    - R4 R1     ; R4:R1 = R1 - R4

## MUL, DIV and MOD Instructions
### Syntax
_{cond} op{S} Rs Rd_  
_{cond} op{S} #imm16 Rd_  
_{cond} op{S} Rs Vd_  
_{cond} op{S} #imm16 Vd_  
_{cond} op{S} Vs Vd_  

**where:**  
* op: MUL, DIV or MOD  
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector   
* Vd: destination vector  
* \#imm16: immediate with 16 bits  

### Operation
Multiply, divide or modulo source from destination and save to destination.  
For MUL and DIV, only last 32 bits will be saved. (If you want to save it as 64 bits, use LDIV or LMUL)

DIV by 0 for integers will either result in the largest positive integer, the least negative integer, or 0 depending on the sign of the numerator.  DIV by 0 for floats will either result in positive infinity, negative infinity, or 0 depending on the sign of the numerator.  

MOD by 0 for integers will produce -1.  

It is strongly advised that assembly code explicitly checks for DIV/MOD by 0 rather than depending on the DIV/MOD by 0 functionality.

### Restrictions  
This instruction is a no-op if the source or destination is a float and the other is an integer.

MOD will become a no-op when operating on floating registers no matter what.

### Examples
    SEQ V0     ; V0 is [0,1,2,3,4...63]
    MOD 0x2 V0 ; V0 is now [0,1,0,1,0,1...]

## LMUL Instructions
### Syntax
_{cond} op{S} Rd1 Rd2_  
_{cond} op{S} Vd1 Vd2_  

**where:**  
* op: LMUL    
* S: an optional suffix  
* cond: an optional condition  
* Rd1: destination register1 
* Rd2: destination register2 
* Vd1: destination vector  
* Vd2: destination vector2   

### Operation
Long Multiply destination1 from destination2 and save to first 32 bits of most significant bits to destination1 and save rest of bits to destination2.  If the source and destination register are the same, it is simply set to 1.
If you want to save it as 32 bits, use DIV or MUL.

### Restrictions  
This instruction is a no-op if the source or destination is a float.
### Condition Flags  
### Examples
    SEQ V0 ; Store [0,1,2...63] in VA and VB
    SEQ V1
    LMUL V1 V2 ; Now together, V1 and V2 have square numbers!  (LMUL was kinda overkill here, V1 is a 0 array.)
    

***  

# Shift Instructions 
## LSR, LSL, ASL and ASR Instructions
### Syntax
_{cond} op{S} Rs Rd_  
_{cond} op{S} #imm16 Rd_  
_{cond} op{S} Rs Vd_  
_{cond} op{S} #imm16 Vd_  
_{cond} op{S} Vs Vd_  

**where:**  
* op: ASR, LSR, LSL or ASL
  + ASR: arithmetic shift right
  + LSR: logical shift right
  + LSL: logical shift left
  + ASL: arithmetic shift left
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#imm16: immediate with 16 bits  

### Operation
shift destination left or right by source and save to destination. 

### Restrictions  
This instruction is a no-op if the source or destination is a float.
### Condition Flags  
### Examples
    CPY 0xFFFF R5 ; Fill lower 16 bits of R5 with 1s.
    CPY 0xFFFF R6
    LSL 0x10 R5 ; Now R5 has 1s in only the 16 upper bits.
    OR R5 R6 ; Now R6 is completely filled with 1s.


***  

# Bitwise Instructions 
## AND, OR, XOR, NAND or NOR Instructions
### Syntax
_{cond} op{S} Rs Rd_  
_{cond} op{S} #imm16 Rd_  
_{cond} op{S} Rs Vd_  
_{cond} op{S} #imm16 Vd_  
_{cond} op{S} Vs Vd_  

**where:**  
* op: AND, OR, XOR, NAND or NOR
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#imm16: immediate with 16 bits  

### Operation
Bitwise operation(and, or, xor, nand, nor) source and destination and save to destination. 

### Restrictions
This instruction is a no-op if the source or destination is a float.
  
### Condition Flags  

### Examples
    CPY 0x1 V0 ; V0 is [1,1,1,1,1...] (1 = 00000001)
    CPY 0x4 V1 ; V1 is [4,4,4,4,4...] (4 = 00000100)
    OR  V0  V1 ; V1 is [5,5,5,5,5...] (5 = 00000101)

***


## NOT Instructions
### Syntax
_{cond} op{S} Rs Rd_   
_{cond} op{S} Rs Vd_  
_{cond} op{S} Vs Vd_  

**where:**  
* op: NOT
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  

### Operation
Bitwise operation(not) source and save to destination. 

### Restrictions  
This instruction is a no-op if the source or destination is a float.

### Condition Flags  
It will set group E and S.
### Examples
    NOT V0 V1 ; V1 is now the inverted bits of V0
    NOT V1 V2 ; Now V2 is a duplicate of V0
    XOR V0 V1 ; Now all bits in V1 are 1