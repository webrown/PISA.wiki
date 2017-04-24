
# Memory Instructions
## CPY Instruction
### Syntax
_{cond} op \#imm12 rd_  
_{cond} op rs rd_  
_{cond} op Vs Vd_  
_{cond} op rs Vd_  

**where:**
* op: CPY
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vs: source vector  
* Vd: destination vector
* \#immd: immediate with 12 bits  

### Operation
Copy values from source to destination.  Can also be used to load an immediate value into a destination.  If the source is a register and the destination is a vector, value in the register is written to every register of the vector.

### Restrictions
None, you can even use this instruction to move the contents of a floating point register into a integer register and vice versa.  Do so at your own peril.
### Condition Flags

### Examples
    CPY #0x02 R3 ; R3 is set to 2
    CPY R3 R4    ; A4 is set to 2 
    CPY R4 V1    ; Every register of vector 1 is set to 2
    CPY #0x03 V0 ; All elements in vector 0 are set to 3
    CPY V0 V1    ; All elements in vectors 0 and 1 are not set to 3

## LOD Instruction
### Syntax
_{cond} op rs rd_  
_{cond} op rs Vd_  

**where:**
* op: LOD
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vd: destination vector

### Operation
Load contents of memory address specified in source register into destination.  If the requested address is inaccessible, loads 0 instead.

### Restrictions
This instruction is a no-op if the source is a float.
### Condition Flags

### Examples
    CPY #0x03 R7  ; Copy 3 into R7 register
    LOD R7 R12    ; Copy whatever word is at address 0x03 into floating point register R12
    LOD R7 V1     ; Copy the word at 0x03 and 63 addresses beyond that into vector 1



## STO Instruction
### Syntax
_{cond} op rs rd_  
_{cond} op Vs rd_  

**where:**
* op: STO
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vs: source vector

### Operation
Store values at source into memory address specified in destination register.

### Restrictions
This instruction is a no-op if the destination is a float.

### Condition Flags
### Examples
    CPY #0x02A R6    ; Copy 0x02A into R6 register
    CPY #0d-44.4 R13 ; Copy -44.4 into R13 floating point register
    STO R13 R6       ; Store -44.4 into address 0x02A.
    LOD R6 R5        ; Uh oh!  Just loaded -44.4 encoded in floating point into an int register!
                     ; If I used it in an arithmetic operation like ADD, I might be surprised by the result!
    





