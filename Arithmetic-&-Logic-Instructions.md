#Arithmetic Instructions 
##ADD and SUB Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: SUB or ADD  
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#immd: immediate with 12 bits  

###Operation
Add or subtract source from destination and save to destination. 

###Restrictions  
###Condition Flags  
###Examples

##MUL, DIV and MOD Instructions
###Syntax
_op{S}{cond} Rs Rd_  
_op{S}{cond} #imm12 Rd_  
_op{S}{cond} Rs Vd_  
_op{S}{cond} #imm12 Vd_  
_op{S}{cond} Vs Vd_  

**where:**  
* op: MUL, DIB or MOD  
* S: an optional suffix  
* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector register  
* Vd: destination vector register  
* \#immd: immediate with 12 bits  

###Operation
Multiply, divide or modulo source from destination and save to destination.  
For MUL and DIV, only last 32 bits will be saved. (If you want to save it as 64 bits, use LDIV or LMUL)
 
###Restrictions  
###Condition Flags  
###Examples

SDIV
UDIV
MUL 
ASR
LSR
LSL
ROR
RRX

Bitwise
AND
OR
XOR
NOR
NOT

Compare
CMP
TST
