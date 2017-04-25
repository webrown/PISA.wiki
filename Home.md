## Welcome to the PISA(Parallel Instruction Set Architecture) wiki!
![](http://people.umass.edu/youngkyunlee/pisa_lol.png)  
**Author:**  
Walter Brown(webrown@umass.edu)  
YoungKyun Lee(youngkyunlee@umass.edu)

**Purpose:**  
GPU-like CPU, we will have modified version of 64 ALU units to compute vector per one instruction.

**Architecture:**  
Von Neumann Architecture (Princeton)  
Data and instruction will be stored in same memory.

**Word size:**  
1 word = 32 bits = 4 bytes 
PISA uses word addressing.

**Endian:**  
Big Endian.  

**Memory size**  
16GB (2^32 addressing space)
Each addressing space will refer a distinct word(=32 bit)

**Total number of registers**  
564 registers (Check Register section)   
* 24 Scalar Registers
 * 4 Integer Return Registers
 * 6 Integer General Register
 * 4 Floating Return Registers
 * 6 Floating General Register
 * 4 Special Registers (Integer Registers)

* 8 64-Word Vector Registers
  * 4 Integer Vector Register 
  * 4 Floating Vector Register 

* 65 Flag Registers(Not directly accessible)  

**Total Instructions**  
 * 2 addressing architecture (Except few vector instructions)
 * 64 instructions (Check Instruction section)
   -Some are not implemented

**Running**
  * Download QT 5.6.2
  * Clone this epic repository
  * cd to the repository
  * Run ./updateQ
  * Run ./run
