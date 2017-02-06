
#Memory Instructions
##CPY Instruction
###Syntax
_op{cond} \#imm12 rd_  
_op{cond} rs rd_  
_op{cond} Vs Vd_  
_op{cond} rs Vd_  

**where:**
* op: CPY
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vs: source vector  
* Vd: destination vector
* \#immd: immediate with 12 bits  

###Operation
Copy values from source to destination.  Can also be used to load an immediate value into a destination.  If the source is a register and the destination is a vector, value in the register is written to every register of the vector.

###Restrictions

###Condition Flags

###Examples
    CPY #0x02 R3 ; R3 is set to 2
    CPY R3 A2    ; A2 is set to 2 
    CPY A2 VA    ; Every register of vector A is set to 2
    CPY A0 #0x03 ; A2 is set to 3
    CPY VA VB    ; B0 is set to 3, B1-B63 are set to 2

##LOD Instruction
###Syntax
_op{cond} rs rd_  
_op{cond} rs Vd_  

**where:**
* op: LOD
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vd: destination vector

###Operation
Load contents of memory address specified in source register into destination.

###Restrictions
Do not request an address that does not exist.  Behavior is ill defined in this case.

###Condition Flags

###Examples
    CPY #0x03 A13 ; Copy 3 into A13 register
    LOD A13 A14   ; Copy whatever word is at address 0x03 into register A14
    LOD A13 VB    ; Copy the word at 0x03 and 63 addresses beyond that into vector B



##STO Instruction
###Syntax
_op{cond} rs rd_  
_op{cond} Vs rd_  

**where:**
* op: STO
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vs: source vector

###Operation
Store values at source into memory address specified in destination register.

###Restrictions
Do not request an address that does not exist.  Behavior is ill defined in this case.

###Condition Flags
###Examples
    CPY #0x02A A42 ; Copy 0x02A into A42 register
    CPY #0x13A B52 ; Copy 0x13A into B42 register
    STO B52    A42 ; Store 0x13A into address 0x02A
    





