# Preprocessor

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
* Binary (#0b at the beginning)  
* Decimal (Default)  
* Hexadecimal (#0x at the beginning)  
* Negative (- at the beginning)  
* float (f at the end)  
### #ALIAS  
### #UNALIAS  
### #STARTMACRO  
### #ENDMACRO  