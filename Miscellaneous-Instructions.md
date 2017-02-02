#Miscellaneous Instructions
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
    ARR VA VB ; ARRanges VA based on the indexes specified by VB

##MVD and MVU Instructions
###Syntax
_op{cond} Vs Vp_  

**where:**  
* op: MVD or MVU    
* cond: an optional condition  
* Vs: source/destination vector 
* Vp: placement vector  

###Operation
Every register in Vs is shifted up or down by an amount specified by the corresponding register in Vs.  In C, this would look something like Vs[(i-Vp[i]) % 64] = Vs[i] for each i (MVD) or Vs[(i+Vp[i]) % 64] = Vs[i] for each i (MVU).

###Restrictions  
Unspecified behavior when two elements are shifted to the same index.

###Condition Flags  
###Examples
    MVU VA VB ; Shift all values right in VA up by an amount specified by VB


##SEQ Instruction
###Syntax
_op{cond} Vd_  

**where:**  
* op: MVD or MVU    
* cond: an optional condition  
* Vd: destination vector 

###Operation
Fill all registers in Vs with a sequence from 0 to 63, such that X0 will be given a value of 0 and X63 will be given a value of 63, where X is the vector the instruction is being performed on.  In C, this would look something like Vd[i] = i for each i.

###Restrictions  
###Condition Flags  
###Examples
    SEQ VB ; Set VB to [0,1,2,3,4...63]
