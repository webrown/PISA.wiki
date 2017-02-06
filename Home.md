##Welcome to the PISA(Parallel Instruction Set Architecture) wiki!
![](http://people.umass.edu/youngkyunlee/pisa_lol.png)  
**Author:**  
Walter Brown(webrown@umass.edu)  
YoungKyun Lee(youngkyunlee@umass.edu)

**Purpose:**  
GPU-like CPU, we will have modified version of 32 ALU units to compute vector per one instruction.

**Architecture:**  
Von Newman Architecture (Princeton)  
Data and instruction will be stored in same memory.

**Word size:**  
32 bits(=4 bytes)  

**Endian:**  
Big Endian.  

**Memory size**  
256MB (2^28 addressing space)

**Total number of registers**  
308 registers (Check Register section)   
* 20 General Registers
* 64 x 4 Vector Registers(hidden)
* 32 Flag Registers(hidden)

**Total number of vector lines**
4 - 12 vector lines

**Total number of instructions**  
(#instruction) - 64 instructions (Check Instruction section)
 
