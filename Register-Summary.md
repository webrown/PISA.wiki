
#Register Summary
* Total Number of register: 304 registers.
* There are only 20 accessible register names.
* Each register can contain up to 32 bits of data.(Since word size = 32 bits)
* Compositions
 + 16 General Registers
   * This includes 3 return registers, 4 integer registers, 4 single precision floating registers.
    * This also includes zero register, link register, stack pointer,base pointer and program counter.
 + 4 Vector lines
   * Each vector lines contain 64 words
 + 32 Flag registers
   * For each register, 16 bits will used to store the status of corresponding register in vector.
    * This means that each register will contain status information for 2 registers. (32 / 2 = 16)
     * You cannot read or write to flag registers directly
