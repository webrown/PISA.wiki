#Flag Registers
These registers will store the status of certain instructions. (To find out each instruction's change the status, read instruction's section).
Although it is possible to change these values manually, this is not advised.

##Name Conventions
There are multiple ways to represent a flag register.
  
FLAGX represents Xth flag register and this will store status information for 2Xth and 2X+1th vector registers.

    FLAG4 ; stores status information for 8th and 9th vector registers.

SFLAGX equals to FLAG{floor(X/2)}.

    SFLAG0  ;= FLAG0
    SFLAG16 ;= FLAG8
    SFLAG17 ;= FLAG8

##Non-vector Operation
The first 16 bits of SFLAG0 will store the status change of any operation that doesn't involve vectors.
 
    CPY #0x0001 R5 ; copy 1 to register #5
    CMP #0X0001 R5 ; compare the value stored in register 5 with 1.

In above code, eq bit of SFLAG0 will be set to 1.  The eq bits of SFLAG1-63 will not be changed.

##Vector Operation
One flag register will contain the status information for two vector registers in one operation. The first 16 bits of flag register will store the status information of of one vector, and other 16 bits will store the status information of another vector. More precisely, the result of an operation involving VA[X] and VB[X] will be stored in FLAG(floor(X/2))

    FLAG5 ; stores status information caused by (VA[10], VB[10], VC[10], or VD[10]) and (VA[11], VB[11], VC[11], or VD[11]),

All flag registers will store the status change of any operation that involve vectors, if the operations change the status. 

    CPY #0x0001 VA ; copy 1 to all registers in vector line A.
    CMP #0X0001 VA ; compare every registers in vector line A with 1.
In above code, eq bit of all flag registers will be set to 1.

##Using Flags
Every instruction has a condition field that contains a flag condition code.  The instruction will be skipped if the appropriate flag bit is not 1.  In assembly, you can specify this by adding the correct suffix to your command.


###Example:
    CPY   0x0 VA ; Fill vector A with 0s
    CPYLT 0x1 VA ; Set vector A to 1 wherever the less than flag is set to 1.  Now you have the flag vector!

##Conditional Codes
Code | Suffix | Description
-----|--------|-------------
0000 |   EQ   | Equals to Zero
0001 |   NE   | Not equals to zero
0010 |   CS   | Carry set
0011 |   CC   | Carry clear
0100 |   MI   | Minus/Negative
0101 |   PL   | Plus/positive
0110 |   VS   | Overflow
0111 |   VC   | No overflow
1000 |   EQ   | Undefined
1001 |   EQ   | Undefined
1010 |   LE   | Less than/equal
1011 |   GE   | Greater than/equal
1100 |   LT   | Less than
1101 |   GT   | Greater than
1110 |   AL   | Always
1111 |   EQ   | Undefined

