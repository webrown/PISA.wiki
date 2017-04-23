# Assembly Syntax  
## Variable  
### Immediate:  
There are three ways to represent immediate values:
* #0b(binary number)
* {number}(decimal number)
* #0x(hexadecimal number)

### Register:  
There are many different ways to represent registers:  
For more details, check register section

### Vector:  
Vector can be represented as following:  
* VX where X is one of {0,1,2,3,4,5,6,7}
* 0-3 are integer vectors
* 4-7 are float vectors

### Example:
    #0x12 ;= #0b10001 = 18
    V0    ;= vector line 0

## Instruction
Instruction has to be at either the start of a line or after conditional keywords. (check Flag Register)  
Instruction can have conditional keywords(see Flag Register) before them to make them conditional instructions.  
If no condition is present, the instruction will happen unconditionally. In other words, their conditional flag will be set to "AL"  
Most instruction as following syntax: {Conditional} INSTRUCTION{S} op1 op2  
~~If an instruction allows the S suffix, that means that the instruction will only modify the flags if the S suffix is used.~~ (Not implemented)  

### Examples:
    LE ADD V1 V2 ;is an instruction
    le add V1 V2 ;is an instruction
    LE add V1 V2 ;is an instruction

## Label
Any label has to be composed of only letters and _[a-ZA-Z_] and end with ":". 
Label has to be at the start of a line.


### Example:
    this_is_label:
    this is not label:
    aaa: ;is a label
    Aaa: ;is a label


## Comment
Any line can be commented by adding ";". Any string after ";" will be considered as a comment
### Example:
    ; This is a comment
    ADD R1 R2 ; ADD R1 R2 is a comment, but this string is not...
    ; ADD R1 R2 is a comment, this line will do nothing.