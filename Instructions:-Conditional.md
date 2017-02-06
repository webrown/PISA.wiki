#Conditional Instruction
##B Instructions
###Syntax
_op{cond} Rd_  
_op{cond} label_ 
_op{cond} \#immd21_ 

**where:**  
* op: B
* cond: an optional condition  
* Rd: destination register
* \#immd: immediate with 21 bits
* label: PC address label

###Operation
Jump to PC address defined in destination register or PC address label.  
BL operation copy the address of next PC to LR.  

You do not need to manually find the instruction line number you want to jump to; you can use a label instead as shown below.

###Restrictions  
Keep the instruction addresses within the proper range.
Range:
* B with Rd: 0-256M
* B with label: 0-2M

###Condition Flags  

###Examples
    CPY 0xA R4       ; R4 starts at 10
    FORLOOPSTART:    ; This is the line we want to jump back to.
    SUB 0x1 R4       ; Subtract 1 from R4
    BPL FORLOOPSTART ; Jump back if R4 is still positive