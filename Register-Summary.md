
#Register Summary
* There are only 28 accessible register names.
* Every scalar register or vector element contains 32 bits of data.  32 bits is 1 word.
* Every register is either floating point or integer.  For a few exceptions, instructions are a no-op when done between a floating point register and an integer register.
* Compositions
 + 20 Scalar Registers
   * This includes 8 return registers and 8 general registers.
   * This also includes link register, stack pointer,base pointer and program counter.
 + 8 Vector registers
   * Each vector register contains 64 words
 + 32 Flag registers
   * For each register, 16 bits will used to store the status of corresponding register in vector.
    * This means that each register will contain status information for 2 registers. (32 / 2 = 16)
     * You cannot read or write to flag registers directly (see RVE and WVE Miscellaneous Instructions)
