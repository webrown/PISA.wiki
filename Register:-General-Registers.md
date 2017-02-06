##General Registers
These registers will be used to support normal operations of other architecture.
For details, please read Composition section of this article.

##Name Convention
It is possible to represents any general register with RX form, where X equals to any integer inclusively between 0 to 15. 

    R0 ; represents zero register.
    R4 ; represents integer register.

However, for the following registers, it is recommended to use their alias names:
 - Zero register (R0 = RZ)
 - Link register (R12 = LR)
 - Stack register (R13 = SP)
 - Base register (R14 = BP)
 - Program counter  (R15 = PC)

Code Examples:

    RZ ; represents zero register
    LR ; link register
    PC ; program counter

##Composition
* R0(=RZ) : Zero register
  - Constant zero (read-only)
* R1-R3 : argument/return registers(x3)
  - By convention, arguments/return values of subroutine will be stored in this.
  - First argument/return values will be stored in R1, and so on...
* R4-R7 : integer registers(x4)
  - Integer values will be stored in these registers.
  - Not recommended to put float values in here.
* R8-R11 :  single precision floating registers(x4)
  - Float values will be stored in these registers.
  - Not recommended to put integer values in here.
* R12 (=LR) : Link register
  - This will store address to caller. 
  - It is not advised to change this value manually. (See BL)
* R13 (=SP) : Stack Pointer
  - Pointer to current stack value.
* R14 (=BP) : Base Pointer
  - Pointer to current base pointer.
* R15 (=PC) : Program Counter
  - Pointer to current address of the program.
  - It is not advised to change this value manually. (See B or BL).
