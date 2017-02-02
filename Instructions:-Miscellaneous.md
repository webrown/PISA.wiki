#Miscellaneous Instructions
##ARR Instruction
###Syntax
op{cond} Vs Vd

**where:**  
* op: ARR 
* cond: an optional condition  
* Vs: source vector  
* Vd: destination vector  

###Operation
Every register in Vd is set to the corresponding value at the index of Vd specified by Vs.  
In C, this would look something like Vd[i] = Vd[Vs[i]] for each i.

If the value in Vs[i] is not a proper index of Vd, that particular element of Vd will not be overwritten.

###Restrictions  


###Condition Flags  

###Examples
    SEQ VC      ; Vector C now contains [0,1,2,3,4,5... 63]
    ARR VA  VC  ; ARRanges VA based on the indexes specified by VB.  This did nothing in this particular case.
    MUL 0x2 VC  ; Vector C now contains [0,2,4,6,8,10...126]
    ARR VA  VC  ; A0 is unchanged, A1 is replaced by whatever was in A2, A2 is replaced by whatever was in A4, and so on.
                ; A32-A63 are also unchanged, as C32-C63 are greater than 63.

##MVD and MVU Instructions
###Syntax
_op{cond} Vs Vd_  
_op{cond} Rs Vd_  
_op{cond} #imm12 Vd_  

**where:**  
* op: MVD or MVU    
* cond: an optional condition  
* Rs: source register
* Vs: source vector 
* Vd: destination vector  
* \#imm12: 12 bits immediates

###Operation
Every register in Vd is shifted up or down by an amount specified by the corresponding registers in Vs.  
In C, this would look something like Vd[(i-Vs[i]) % 64] = Vd[i] for each i (MVD) or Vd[(i+Vs[i]) % 64] = Vd[i] for each i (MVU).

###Restrictions  
Unspecified behavior when two elements are shifted to the same index.

###Condition Flags  
###Examples
    MVU VA VB ; Shift all values right in VA up by an amount specified by VB


##SEQ Instruction
###Syntax
_op{cond} Vd_  

**where:**  
* op: SEQ
* cond: an optional condition  
* Vd: destination vector 

###Operation
Fill all registers in Vs with a sequence from 0 to 63, such that X0 will be given a value of 0 and X63 will be given a value of 63, where X is the vector the instruction is being performed on.  In C, this would look something like Vd[i] = i for each i.

###Restrictions  
###Condition Flags  
###Examples
    SEQ VB ; Set VB to [0,1,2,3,4...63]
