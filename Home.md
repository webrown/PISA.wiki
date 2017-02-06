##Welcome to the PISA(Parallel Instruction Set Architecture) wiki!
![](http://people.umass.edu/youngkyunlee/pisa_lol.png)
**Author:**  
Walter Brown  
YoungKyun Lee(youngkyunlee@umass.edu)

**Purpose:**  
GPU-like CPU, we will have modified version of 32 ALU units to compute vector per one instruction.

**Architecture:**  
Von Newman Architecture (Princeton)

**Word size:**  
32 bits or 4 bytes

**Endian:**  
Big Endian (FIXED)

**Number of registers**  
304 registers(only 64 of them can be managed individually.)


###Conventions:  
Immediate values have a # in front of them.  
Vectors have a V in front of them.  The only vectors are A, B, C, and D.
Anything else is a register.