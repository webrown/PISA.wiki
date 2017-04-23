# Preprocessor
(Preprocessor can be either lowercase or uppercase, but fo documentation purposes, we will only use UPPERCASE format.)

### #MERGE  
Format: #MERGE _filename_  
: merge _filename_ with the current document.  

-Unlike #IMPORT, #MERGE process the source code.  
-Assembler will immediately start to process the _filename_ after the line #MERGE is declared.  
-_filename_ name has to all LOWERCASE.  
-#MERGE assumes that _filename_ is in same directory as the file that is getting assembled.  


### #IMPORT (Not implemented)  
Format: #IMPORT _filename_
: Link _filename_ with the current document.  
-Unlike #MERGE, #IMPORT process the assembled code.  
-Assembler will immediately start to process the _filename_ after the line #MERGE is declared.  
-_filename_ name has to all LOWERCASE.  
-#IMPORT assumes that _filename_ is in same directory as the file that is getting assembled.  

### #DATA  
Format: #DATA  
: Any value, except comment, proceed after #DATA header will considered as data.  

      #DATA   
      1 2 3 4 5 6 ; this will directly place 1, 2, 3, 4, 5, 6 in memory.  

-Value can be in many different formats:  
* Binary (#0b at the beginning) : range[0-2^32-1]
* Decimal (Default) : range[0-2^32-1]
* Hexadecimal (#0x at the beginning) : range[0-2^32-1]
* Negative (- at the beginning) : range[-2^31 - 2^32-1]
* float (f at the end)  : range[32 bit float range]

    #0b10101 ; binary format  
    1234     ; natural format  
    #0xDEAD  ; hexadecimal format  
    -4       ; negative number format  
    1.24     ; float format  

-Any instruction after #DATA will cause error  

### #ALIAS  
Format: #ALIAS _aliasname_ _regname_  
: Assign different name to a register or immediate

    #ALIAS F0 R10
    #ALIAS VF3 R31

-Each register or immediate can have multiple aliases.  
-Each alias can only point to one immediate or register.  
-(To assign same alias for two different variable, use #UNALIAS first.)  
  
### #UNALIAS  
Format: #UNALIAS _aliasname_
: Remove aliased name 

### #DEFINEMACRO  
Format: #DEFINEMACRO  
: start declaring macro  

### #ENDMACRO  
Format: #ENDMACRO  
: finish declaring macro

-If macro declaration is not ended until EOF, assembler will complain. 


