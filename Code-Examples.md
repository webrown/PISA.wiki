##Adding numbers in a vector line.
    SEQ VB
    MOD #0b2 VB
    CPY VC
    ADD #1 VC
    MOD #0b2 VC 
    MUL VA VB
    MUL VC VA
    MVD #1 VA
    ADD VA VB
    SEQ VD
    LSR #1 VD
    MUL VC VD
    MVD VD VA
   
    
    