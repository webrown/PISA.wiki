#Conditional Instructions 
##B and BL Instructions
###Syntax
_op{cond} Rd_  
_op{cond} label_ 

**where:**  
* op: B or BL
* cond: an optional condition  
* Rd: destination register
* label: PC address label

###Operation
Jump to PC address defined in destination register or PC address label.  
BL operation copy the address of next PC to LR.  
Range:
* B with Rd: 12MB
* B with label: 
* BL with RD: 
* BL with label:

###Restrictions  
###Condition Flags  
###Examples
