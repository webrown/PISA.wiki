#Miscellaneous Operations
##ARR Instruction
###Syntax
op{cond} Vs Vp

op: ARR
cond: an optional condition  
Vs: Source/destination vector
Vp: Placement vector  

###Operation
Every register in Vs is set to the corresponding value at the index of Vs specified by Vp.  In C, this would look something like Vs[i] = Vs[Vp[i]] for each i.

###Examples
ARR VA VB

ARR VC VD


IN PROGRESSS

MVU Vs Vp
Ex. MVU VA VB
Desc.  Every register in Vs is shifted up by an amount specified by the corresponding register in Vs.  In C, this would look something like Vs[(i+Vp[i]) % 64] = Vs[i] for each i.

MVD Vs Vp
Ex. MVD VA VB
Desc.  Every register in Vs is shifted down by an amount specified by the corresponding register in Vs.  In C, this would look something like Vs[(i-Vp[i]) % 64] = Vs[i] for each i.

SEQ Vs
Ex.  SEQ B
Desc.  Fill all registers in Vs with a sequence from 0 to 63, such that X0 will be given a value of 0 and X63 will be given a value of 63, where X is the vector the instruction is being performed on.  In C, this would look something like Vs[i] = i for each i.
