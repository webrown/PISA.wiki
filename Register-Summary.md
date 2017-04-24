
# Register Summary
* There are only 32 accessible register names.
* Every scalar register or vector element contains 32 bits of data.  32 bits is 1 word.
* Every register is either floating point or integer.  Instructions sometimes become no-ops depending on the types of their registers.
* Composition
  * 24 Scalar Registers
    * This includes 8 return registers and 12 general registers.
    * This also includes link register, stack pointer,base pointer and program counter.
  * 8 Vector registers
    * Each vector register contains 64 words
    * You cannot read or write to vector registers directly (see RVE and WVE Miscellaneous Instructions)

  * 65 Flag registers
    * For each register, 16 bits will used to store the status of corresponding register in vector.
    * Each word in a vector will have corresponding flag register.
    * There is one scalar flag register to contain the flag information for scalar computations
    * Flag registers cannot be directly read or written to
    * For the exception of STO and LOD, binary vector operations use the 64 vector flag registers and will apply the operation on a word only if their condition is met in the matching flag register.
    * All other operations will be squashed unless their condition in the scalar flag register is met.