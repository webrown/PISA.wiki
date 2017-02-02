
#Memory Instructions
##CPY Instruction
###Syntax
op{cond} \#imm12 rd
op{cond} rs rd
op{cond} Vs Vd
op{cond} rs Vd

**where:**
* op: CPY
* cond: an optional condition  
* Rs: source register  
* Rd: destination   
* Vs: source vector  
* Vd: destination vector
* \#immd: immediate with 12 bits  

###Operation
Copy values from source to destination.  Can also be used to load an immediate value into a destination.  If the source is a register and the destination is a vector, value in the register is written to every register of the vector.


###Examples
    CPY #0x02 R3 ; R3 is set to 2
    CPY R3 A2    ; A2 is set to 2 
    CPY A2 VA    ; Every register of vector A is set to 2
    CPY A0 #0x03 ; A2 is set to 3
    CPY VA VB    ; B0 is set to 3, B1-B63 are set to 2


LDR src dest
Ex. LDR A13 A10
Desc.  Load contents of memory address specified in src register into register dest

LDR src Vdest
Ex. LDR A13 VA
Desc.  Load contents from memory address specified in src register to 64 beyond that into dest vector.

STR src dest
Ex. STR A10 B52 
Desc.  Store the contents of src register in memory address specified in the dest register.

STR Vsrc dest
Ex. STR VA B52 
Desc.  Store the contents of src vector to the memory between address the address contained in register dest and 64 beyond that.
