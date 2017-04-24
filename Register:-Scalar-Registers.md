## Scalar Registers
These registers will be used to support normal operations of other architecture.
For details, please read Composition section of this article.

## Name Convention
It is possible to represents any general register with RX form, where X equals to any integer inclusively between 0 to 23. 

    R4 ; represents integer register.

However, for the following registers, it is recommended to use their alias names:
 - Link register (R20 = LR)
 - Stack register (R21 = SP)
 - Base register (R22 = BP)
 - Program counter  (R23 = PC)

Code Examples:

    LR ; link register
    PC ; program counter

## Composition
* R0-R3 (=RI0-3) : integer argument/return registers(x4)
  - By convention, arguments/return values of subroutine will be stored in this.
  - First argument/return values will be stored in R0, and so on...
* R4-R9 (=GI0-5) : general integer registers(x6)
  - Integer values will be stored in these registers.
  - Not recommended to put float values in here.
* R10-R13 (=RF0-3) : single precision floating argument/return registers(x4)
  - By convention, arguments/return values of subroutine will be stored in this.
  - First argument/return values will be stored in R8, and so on...
* R14-R19 (=GF0-5) :  single precision floating registers(x6)
  - Float values will be stored in these registers.
  - Not recommended to put integer values in here.
* R20 (=LR) : Link register (integer register)
  - This will store address to caller. 
  - It is not advised to change this value manually. (See BL)
* R21 (=SP) : Stack Pointer (integer register)
  - Pointer to current stack value.
* R22 (=BP) : Base Pointer (integer register)
  - Pointer to current base pointer.
* R23 (=PC) : Program Counter (integer register)
  - Pointer to current address of the program.
  - It is not advised to change this value manually. (See B or BL).
