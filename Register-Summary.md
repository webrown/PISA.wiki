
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

#Flag Registers
* R272-303(=FLAG0-FLAG32): Flag registers, use not advised
