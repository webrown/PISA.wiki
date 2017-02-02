##Vector Registers
There are four vector lines in this architecture. Each line contains 64 registers and they can be indexed by using SEQ.
Although it is possible, it is not advised to use vector registers individually. 

## Name Convention
To represent vector line , use VX, where X equals to one of {A,B,C,D}. 
 
    VA ; represents vector line A.  
    VD ; represents vector line B.  
To represent individual register in a vector line, use XY, where X equals to one of {A,B,C,D} and Y equals to the index of the register{0-63}. 

    A43 ; represents 43th register on vector line A  
    D24 ; represents 24th register on vector line D  
Although it is possible to call register by RX syntax, it is advised against to use this syntax.

    R146 ; represents C2 register.  

##Compositions:
* R16-79  (=A0-A63):  Vector A registers
* R80-143 (=B0-B63):  Vector B registers
* R144-207(=C0-C63):  Vector C registers
* R208-271(=D0-D63):  Vector D registers