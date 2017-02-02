#Arithmetic Instructions 
##ADD and SUB Instructions
###Syntax
op{S}{cond} Rs Rd  
op{S}{cond} #imm12 Rd  
op{S}{cond} Rs Vd  
op{S}{cond} #imm12 Vd  
op{S}{cond} Vs Vd  

op: SUB or ADD  
S: an optional suffix  
cond: an optional condition  
Rs: source register  
Rd: destination register  
Vs: source vector register  
Vd: destination vector register  
\#immd: immediate with 12 bits  

###Operation
Add or subtractsource from destination and save to destination. 

###Examples

##MUL, DIV and MOD Instructions
###Syntax
op{S}{cond} Rs Rd  
op{S}{cond} #imm12 Rd  
op{S}{cond} Rs Vd  
op{S}{cond} #imm12 Vd  
op{S}{cond} Vs Vd  

op: MUL, DIB or MOD  
S: an optional suffix  
cond: an optional condition  
Rs: source register  
Rd: destination register  
Vs: source vector register  
Vd: destination vector register  
\#immd: immediate with 12 bits  

###Operation
Multiply, divide or modulo source from destination and save to destination.
For MUL and DIV, only last 32 bits will be saved. (If you want to save it as 64 bits, use LDIV or LMUL) 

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
