##Vector Registers
There are four vector lines in this architecture. Each line contains 64 registers and they can be indexed by using SEQ.
Individual elements of vectors can be read and modified using RVE and WVE, although these commands should be used sparsely.

## Name Convention
To represent a vector line , use VX where X is A,B,C, or D. 
 
    ADD VA VD ; Add the values in VA to the values in VD.

Although it is possible to call vectors using RX syntax, it is advised against to use this syntax.

* R16 :  Vector A registers
* R17 :  Vector B registers
* R18 :  Vector C registers
* R19 :  Vector D registers

The two commands below do the same thing:

    WVE R4 VB  42 ; Beautiful
    WVE R4 R17 42 ; Why would yo do this to yourself?
