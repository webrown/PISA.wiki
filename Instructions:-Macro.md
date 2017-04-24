(These are macroes that are defined by using MACRO preprocessor. (Check preprocessor))  
(Default Macroes are defined in DefaultMacro file)  
# Macro
## MOV Instructions
### Header  
MOV $0 $1

### Body  
CPY $0 $1  

### Operation
Same as CPY instruction
### Examples
    MOV R1 R2 ; = CPY R1 R2

## PUSH Instructions
### Header  
PUSH $0  
### BODY  
STO SP $0  
ADD 1 SP  

### Operation
Push the value onto stack.    
### Examples
    PUSH R1 ; push the value of R1 on stack. 

## POP Instructions
### Header  
POP $0  
### BODY  
SUB 1 SP  
LOD SP $0   

### Operation
Pop the value from stack and store in the register.    
### Examples
    POP R1 ; Pop from the stack and store the value in stack

