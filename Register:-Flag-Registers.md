# Flag Registers
These registers will store the status of certain instructions. (To find out each instruction's change the status, read instruction's section).
These registers cannot be directly accessed.

## Name Conventions
Every flag register can store the status for two registers, one with the first half of its bits and one with the second half.
  
Within this document, FLAGX represents Xth flag register and this will store status information for 2Xth and 2X+1th vector registers.

## Scalar Operation
The first 16 bits of FLAG0 will store the status change of any operation that doesn't involve vectors.
 
    CPY #0x0001 R5 ; copy 1 to register #5
    CMP #0X0001 R5 ; compare the value stored in register 5 with 1.
    NE B NOTGOINGHERE
    EQ B GOINGHERE

In above code, eq bit of the first half of FLAG0 will be set to 1.  The other eq flags will not be changed.

## Vector Operation
One flag register will contain the status information for two vector registers in one operation. The first 16 bits of flag register will store the status information of of one vector, and other 16 bits will store the status information of another vector. More precisely, the result of an operation involving V0[X] and V1[X] will be stored in FLAG(floor(X/2))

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


## Conditional Codes
No. | Code | Suffix | Group | Description 
----|------|--------|-------|-------------
00  | 0000 |   EQ   |E| Equals
01  | 0001 |   NE   |E| Not equals
02  | 0010 |   CS   |C| Carry set
03  |0011 |   CC   |C| Carry clear
04  |0100 |   MI   |S| Minus/Negative
05  |0101 |   PL   |S| Plus/positive
06  |0110 |   VS   |O| Overflow
07  |0111 |   VC   |O| No overflow
08  |1000 |   DZ   |D| Divide by 0
09  |1001 |   NZ   |D| Not Divide by 0
10  |1010 |   LE   |E| Less than/equal
11  | 1011 |   GE   |E| Greater than/equal
12  |1100 |   LT   |E| Less than
13 |1101 |   GT   |E| Greater than
14|1110 |   AL   |A| Always
15|1111 |   UN   |U| Undefined

