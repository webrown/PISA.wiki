
#Register Summary
* Total Number of register: 304 registers.
* Each register can contain up to 32 bits of data.(Since word size = 32 bits)
* Compositions
 + 16 General Registers
   * This includes 3 return registers, 3 integer registers, 3 single precision floating registers.
    * This also includes zero register, link register, stack pointer,base pointer and program counter.
 + 4 Vector lines
   * Each vector lines contain 64 registers
 + 32 Flag registers
   * For each register, 16 bits will used to store the status of corresponding register in vector.
    * This means that each register will contain status information for 2 registers. (32 / 2 = 16)



#General Registers
* R0 : Zero register
  - Constant zero (read-only)
* R1-R3 : return registers
* R4-R7 : integer registers
* R8-R11 :  single precision floating registers
* R12 (=LR) : Link register
* R13 (=SP) : Stack Pointer
* R14 (=BP) : Base Pointer
* R15 (=PC) : Program Counter

#Vector Registers
* R16-79(=A0-A63): Vector A registers
* R80-143(=B0-B63): Vector B registers
* R144-207(=C0-C63): Vector C registers
* R208-271(=D0-D63): Vector D registers

#Flag Registers
* R272-303(=FLAG0-FLAG32): Flag registers, use not advised
