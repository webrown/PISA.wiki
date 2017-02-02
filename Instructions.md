##Arithmetic & Logic Instructions

ADD src1 src2 des
ADD src1 #immediate des
ADD src1vec #immediate des

ADD


SUB
SDIV
UDIV
MOD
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

## Memory Instructions
CPY src dest 
Ex. CPY R2 R7
Desc.  Copy value in src register into dest register.

CPY #immediate dest
Ex. CPY #0x02 R3
Desc.  Copy #immediate into dest register.

CPY #immediate Vdest
Ex. CPY #0x02 VB
Desc.  Copy #immediate into every register in destination vector.

CPY Vsrc Vdest
Ex. CPY VA VB
Desc.  Copy all values in src vector into dest vector.

LDR src dest
Ex. LDR A13 A10
Desc.  Load contents of memory address specified in src register into register dest

LDR src Vdest
Ex. LDR A13 VA
Desc.  Load contents from memory address specified in src register to 64 beyond that into dest vector.

STR src dest
Ex. STR A10 B52 
Desc.  Store the contents of src register in memory address specified in the dest register.

STR Vsrc dest
Ex. STR VA B52 
Desc.  Store the contents of src vector to the memory between address the address contained in register dest and 64 beyond that.

##Control Instructions
B

BL

##Vector Instructions

Shift Operations:
ARR Vsrc Vorder Vdest
Ex. ARR VA VB VC
Desc.  Every register in dest vector is filled with a value from src vector, the index of which is specified by the corresponding element in the order vector.  

MVL Vsrc Vshift Vdest
MVR Vsrc Vshift Vdest

Vector Operations:
SEQ destvec
Ex.  SEQ B
Desc.  Fill all registers in destvec with a sequence from 0 to 63, such that X0 will be given a value of 0 and X63 will be given a value of 63, where X is the vector the instruction is being performed on.
