##Flag Registers
These registers will store the status of instructions. (To find out each instructions change the status, read Instructions section).
Although it is possible to change these values manually, it is not advised to change them manually.

###Non-vector Operation
The first 16 bits of R272 or FLAG0, or SFLAG0 will store the status change of any operation that doesn't involve vectors.
 
    CPY #0x0001 R5 ; copy 1 to register #5
    CMP #0X0001 R5 ; compare the value stored in register 5 with 1.
In above code, eq bit of SFLAG0 will be set to 1 and no other flags will be changed.

###Vector Operation
One flag register will contain the status information for two vector registers in one operation. The first 16 bits of flag register will store the status information of of one vector, and other 16 bits will store the status information of another vector. More precisely, the result of operation involving RAX and RBX will be stored in FLAG(floor(X/2))

    FLAG5 ; stores status information caused by (VA10, VB10, VC10, or VD10) and (VA11, VB11, VC11, or VD11).


All flag registers will store the status change of any operation that involve vectors, if the operations change the status. 

    CPY #0x0001 VA ; copy 1 to all registers in vector line A.
    CMP #0X0001 VA ; compare every registers in vector line A with 1.
In above code, eq bit of all flag registers will be set to 1.







##Name Conventions

##Compositions
* R272-303(=FLAG0-FLAG32=SFLAG0-SFLAG64): Flag registers.


#Example:
    CPY   0x0 VA ; Fill vector A with 0s
    CPYLT 0x1 VA ; Set vector A to 1 wherever the less than flag is set to 1.  Now you have the flag vector!