## Vector Registers
There are four vector lines in this architecture. Each line contains 64 registers and they can be indexed by using SEQ.
Individual elements of vectors can be read and modified using RVE and WVE, although these commands should be used sparsely.

## Name Convention
To represent a vector line , use VX where X is a number between 0 to 7.  

## Composition
* Integer Vectors
 * V0
 * V1
 * V2
 * V3
* Floating Vectors
 * V4
 * V5
 * V6
 * V7
 
##Example
    ADD V1 V2 ; Add the values in V1 to the values in V2.

