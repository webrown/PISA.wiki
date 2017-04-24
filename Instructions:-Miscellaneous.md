# Miscellaneous Instructions

Several of these instructions have been removed.  This is because arranging elements within vectors seemed to be an operation that was too complicated to be utilized by a compiler.

## ARR Instruction (removed)
### Syntax
_{cond} op Vs Vd_

**where:**  
* op: ARR 
* cond: an optional condition  
* Vs: source vector  
* Vd: destination vector  

### Operation
Every register in Vd is set to the corresponding value at the index of Vd specified by Vs.  
In C, this would look something like Vd[i] = Vd[Vs[i]] for each i.

If the value in Vs[i] is not a proper index of Vd, that particular element of Vd will not be overwritten.

### Restrictions  
This instruction is a no-op if the source is a float.  Floating point indexes don't make sense!
### Examples
    SEQ V2      ; Vector 2 now contains [0,1,2,3,4,5... 63]
    ARR V2  V0  ; ARRanges V0 based on the indexes specified by V2.  This did nothing in this particular case.
    MUL 0x2 V2  ; Vector 2 now contains [0,2,4,6,8,10...126]
    ARR V2  V0  ; V0[0] is unchanged, V0[1] is replaced by whatever was in V0[2], and so on.
                ; V0[32]-V0[63] are also unchanged, as V2[32]-V2[63] are greater than 63.

## MVD and MVU Instructions (removed)
### Syntax
_{cond} op Vs Vd_  
_{cond} op Rs Vd_  
_{cond} op #imm16 Vd_  

**where:**  
* op: MVD or MVU    
* cond: an optional condition  
* Rs: source register
* Vs: source vector 
* Vd: destination vector  
* \#imm16: 12 bits immediates

### Operation
Every register in Vd is shifted up or down by an amount specified by the corresponding registers in Vs.  
In C, this would look something like Vd[(i-Vs[i]) % 64] = Vd[i] for each i (MVD) or Vd[(i+Vs[i]) % 64] = Vd[i] for each i (MVU).

### Restrictions  
Unspecified behavior when two elements are shifted to the same index.
This instruction is a no-op if the source is a float.

### Condition Flags  
### Examples
    MVU V0 V1 ; Shift all values right in V1 up by an amount specified by V0


## SEQ Instruction
### Syntax
_{cond} op Vd_  

**where:**  
* op: SEQ
* cond: an optional condition  
* Vd: destination vector 

### Operation
Fill all registers in Vs with a sequence from 0 to 63, such that X[0] will be given a value of 0 and X[63] will be given a value of 63, where X is the vector the instruction is being performed on.  In C, this would look something like Vd[i] = i for each i.

### Restrictions  
### Condition Flags  
### Examples
    SEQ V0       ; Set V0 to [0,1,2,3,4...63]
    MUL #0d-1 V0 ; V0 is [0, -1, -2...]
    ADD #0d63 V0 ; V0 is [63, 62... 0]
    ARR V0 V1    ; Reverse the order of V1

## RVE Instruction
### Syntax
_{cond} op Vs \#imm6 rs_  
_{cond} op Vs rs rs_  

**where:**
* op: RVE
* cond: an optional condition  
* rs: source register  
* rd: destination   
* Vs: source vector  
* \#immd: immediate with 6 bits  

### Operation
Reads a Vector Element and writes it in a register.  The index stated by rs is taken modulo 64.

### Restrictions
This instruction is a no-op if rs is a float.
### Condition Flags

### Examples
    RVE V0 #0x3 R4 ; Load the contents of V0[3] into register R4
    RVE V1 R4 R5   ; Put V1[i] in R5, where i is the index taken from register V0[3]

## WVE Instruction
### Syntax
_{cond} op rs \#imm6 Vd_  
_{cond} op rs rd Vd_  

**where:**
* op: WVE
* cond: an optional condition  
* rs: source register  
* rd: destination register  
* Vd: destination vector  
* \#immd: immediate with 6 bits  

### Operation
Writes a value into a Vector Element.  The index stated by rd is taken modulo 64.

### Restrictions
This instruction is a no-op if rd is a float.

### Condition Flags

### Examples
    RVE V0 #0x3F R4 ; Load the contents of V0[63] into register R4
    ADD 0x1 R4      ; Increment the value by 1
    WVE R4 V0 0x3F  ; Store the incremented value




# Reduction Instructions
## MOE and SOE Instructions
### Syntax
_op{S}{cond} Vs Rd_  

**where:**  
* op: MOE or SOE
  + MOE: Multiplication Of Elements
  + SOE: Sum of Elements
* S: an optional suffix  
* cond: an optional condition  
* Rd: destination register  
* Vs: source vector register  

### Operation
Adds/multiplies all elements in a vector and puts the result in the output register.
### Restrictions
This instruction is a no-op if the source or destination is a float and the other is an integer.
### Condition Flags
### Examples
    CPY #0d1 V0 ; Copy 1s into all elements of V0.  Recall that there are 64 elements in V0.
    SOE V0 R2   ; R2 now has 64 in it.


# Casting
## TOI and TOF
### Syntax
_op{cond} Rs Rd_  
_op{cond} Vs Vd_  

**where:**  
* op: TOI or TOF
  + TOI: convert TO Integer
  + TOF: convert TO Float

* cond: an optional condition  
* Rs: source register  
* Rd: destination register  
* Vs: source vector  
* Vd: destination vector  

### Operation
Converts value in source into an integer by rounding down or a float and places the result in destination.  Source does not mutate.

These instructions do not change the type of the destination.  For example, you can use TOI to place an integer into a floating point register, but the bits of that integer will be interpreted as a float if an operation such as addition is done on it.

### Restrictions
None, this instruction allows the source and destination to be floats or integers and does not require them to be the same type.  Be very careful.
### Condition Flags  
### Examples
    CPY #0d1.15 R12 ; Store 1.15 into floating point register 12
    MUL #0d2 R12    ; Double R12 (now it's 2.3)
    TOI R12 R4      ; Place the integer version of R12 into R4.  Now R4 contains 2
    TOF R4 R12      ; Place the rounded-down 2 back into R12.
    MUL #0d2 R12    ; R12 now contains 4.0