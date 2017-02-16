#Assembly Syntax
##Variable
###Immediate: 
There are four ways to represent immediate values:
* #0b(binary number)
* #0d(decimal number)
* #(decimal number)
* #0x(hexadecimal number)

###Register:  
There are many different ways to represent registers:  
For more details, check register section

###Vector:  
Vector can be represented as following:  
* VX where X is one of {A,B,C,D}

###Example:
    #0x12 ;= #0b10001 = #0d18
    RZ    ;= R0 
    VA    ;= vector line A

##Instruction
Instruction has to be either all upper case letters or lower case letters.  
Instruction has to be at the start of a line.  
Instruction can have conditional keywords(see Flag Register) immediately after the last letter of the instruction.  
Some instructions have two ways of writing them.
Most instruction as following syntax: INSTRUCTION{CONDITION} op1 op2  
If an instruction allows the S suffix, that means that the instruction will only modify the flags if the S suffix is used.

###Examples:
    ADDLE V1 V2 ;is an instruction
    addle V1 V2 ;is an instruction
    addLE V1 V2 ;is not an instruction

##Label
Any label has to be composed of only lower case and _ and end with ":". 
Label has to be at the start of a line.


###Example:
    this_is_label:
    this is not label:
    aaa: ;is a label
    Aaa: ;is not a label


##Comment
Any line of instruction can be commented by adding ";". Any strings after ";" will be considered as a comment
###Example:
    ; This is a comment
    ADD R1 R2 ; is not a comment
    ; ADD R1 R2 is a comment