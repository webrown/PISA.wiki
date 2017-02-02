##Flag Registers
These registers will store the status of instructions. (To find out each instructions change the status, read Instructions section).
Although it is possible to change these values manually, it is not advised to change them manually.
For each flag register, status information for two vector registers will be stored. 

    FLAG5 ; stores status information caused by (VA10, VB10, VC10, or VD10) and (VA11, VB11, VC11, or VD11).

The first 16 bits of flag register will store the status information for the result of one vector, and other 16 bits will store the status information for another vector.




##Name Conventions

##Compositions




* R272-303(=FLAG0-FLAG32=SFLAG0-SFLAG64): Flag registers.


#Example:
    CPY   0x0 VA ; Fill vector A with 0s
    CPYLT 0x1 VA ; Set vector A to 1 wherever the less than flag is set to 1.  Now you have the flag vector!