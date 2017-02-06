##Vector Registers
There are four vector lines in this architecture. Each line contains 64 registers and they can be indexed by using SEQ.
Individual elements of vectors can be read and modified using RVE and WVE, although these commands should be used sparsely.

## Name Convention
To represent a vector line , use VX where X is A,B,C, or D.  
In other words, there are four vectors as following:  
* VA
* VB
* VC
* VD
 
##Example
    ADD VA VD ; Add the values in VA to the values in VD.

