#Conditional Instruction
##B and BL Instructions
###Syntax
_op{cond} Rd_  
_op{cond} label_ 
_op{cond} \#immd22_ 

**where:**  
* op: B or BL
 + B : Branch
 + BL : Branch and Link
* cond: an optional condition  
* Rd: destination register
* \#immd: immediate with 22 bits
* label: PC address label

###Operation
Jump to PC address defined in destination register or PC address label.  
BL operation copy the address of next PC to LR.  

You do not need to manually find the instruction line number you want to jump to; you can use a label instead as shown below.

B and BL instructions are frequently conditional.  For a listing of all condition flags that can be used, see Flag Registers.

###Restrictions  
Keep the instruction addresses within the proper range.
Range:
* B with Rd: 0-4G
* B with label: 0-4M

###Condition Flags  

###Examples
    BL MYFUNCTION    ; Want to call MYFUNCTION 3 times
    BL MYFUNCTION    ; Each time we automatically store our PC value to LR
    BL MYFUNCTION    ; This lets us follow that value back upon returning.

    MYFUNCTION:      ; Label as the beginning of a function
    CPY 0xA R4       ; R4 starts at 10
    FORLOOPSTART:    ; Label as the start of a loop
    SUB 0x1 R4       ; Subtract 1 from R4
    BPL FORLOOPSTART ; Jump back if R4 is still positive
    B LR             ; Return

    
#Compare Instruction
##CMP Instruction
###Syntax
_op{cond} Rs1 Rs2_  
_op{cond} #imm16 Rs1_  
_op{cond} Rs1 Vs1_  
_op{cond} #imm16 Vs1_  
_op{cond} Vs1 Vs2_  

**where:**  
* op: CMP
* S: an optional suffix  
* cond: an optional condition  
* Rs1: source register 1 
* Rs2: destination register 2
* Vs1: source vector 1 
* Vs2: destination vector 2
* \#imm16: immediate with 12 bits  

###Operation
Compare source and destination and change the status flag accordingly.

###Restrictions  
This instruction is a no-op if the source or destination is a float and the other is an integer.

###Condition Flags  
It will set group E.
###Examples
    CPY 0x0 R4       ; R4 starts at 0
    FORLOOPSTART:    ; This is the line we want to jump back to.
    ADD 0x1 R4       ; Add 1 to R4
    CMP 0xA R4       ; Get flags, is 10 greater than R4?
    BGT FORLOOPSTART ; Jump back if 10 is still greater than R4.
