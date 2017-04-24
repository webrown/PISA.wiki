# Flag Registers
These registers will store the status of certain instructions. (To find out each instruction's change the status, read instruction's section).  
These registers cannot be directly accessed.

## Name Conventions
Every flag register can store the status for two registers, one with the first half of its bits and one with the second half.
  
Within this document, FLAGX represents Xth flag register and this will store status information.  

## Scalar Operation
The first 16 bits of FLAG0 will store the status change of any operation that doesn't involve vectors.
 
    CPY #0x0001 R5 ; copy 1 to register #5
    CMP #0X0001 R5 ; compare the value stored in register 5 with 1.
    NE B NOTGOINGHERE
    EQ B GOINGHERE

In above code, eq bit of the first half of FLAG0 will be set to 1.  The other eq flags will not be changed.

## Vector Operation
One flag register will contain the status information for two vector registers in one operation. The first 16 bits of flag register will store the status information of of one vector, and other 16 bits will store the status information of another vector. More precisely, the result of an operation involving V0[X] and V1[X] will be stored in FLAGX

All flag registers will store the status change of any operation that involve vectors, if the operations change the status. 

    CPY #0x0001 V0 ; copy 1 to all registers in vector line 0.
    CMP #0X0001 V0 ; compare every registers in vector line 0 with 1.

In above code, eq bit of all flag registers will be set to 1.

## Using Flags
Every instruction has a condition field that contains a flag condition code.  The instruction will be skipped if the appropriate flag bit is not 1.  In assembly, you can specify this by putting the proper flag name before an instruction.  If no flag name is listed, the flag name is assumed to be AL.  AL flags are always 1.

For many instructions, an S suffix is needed to allow the instruction to change the flags.

### Example:
    CPY   0x0 V0  ; Fill vector A with 0s
    LT CPY 0x1 V0 ; Set vector 0 to 1 wherever the less than flag is set to 1.  Now you have the flag vector!




