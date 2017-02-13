##Sum numbers in a vector line.
    ;R1 contains the address of array
    ;Sum of any set of elements in array <= 2^31
    ;R2 contains the size of array (For simplicity, let's say the size of array is 64+m, where m is divisible by 64)
    ;Return will be in R1
    sum:
    ADD R2 R1          ; R2 = R1 + R2;
    CPY R1 VA          ; load R1 to R+64*4 on VA.
    do1: 
    ADD #0x80 R1       ; R1 += 64 * 4
    CPU R1 VB          ; load next part of array to VB
    ADD VB VA          ; VA = VA +VB
    whlie:
    CMP R1 R2          ; compare R1 R2
    BNE do1            ; If R1 and R2 is not equal goto do
    
    CPY LR R3          ; save link reg value to R3
    B  condense        ; goto condense
    CPY VA0 R1         ;  put in VA0 in R1
    BL R3              ; return to the caller

    condense:
    CPY #0x40 R1       ; R1 = 64
    SEQ VC             ; VC = [0,1,2, ... 63]
    do2:
    CMP R1 VC          ; compare VC and R1
    ASR #0x01 R1       ; R1 = R1 / 2
    CPYGT VA VB        ; Copy if reg indexes are greater than R1
    MVD R1 VB          ; move down VB(align VB to match with VA)
    ADD VA VB          ; add VA and VB and save it in VB
    while:
    CMP R1 #1          ; compare R1 and 1
    BNE do2            ; if R1 is not zero, then go back to do label
    BL LR              ; return to caller

    
   
##Loading an array from memory into the registers
    SEQ VA             ; vector A is [0,1,2,3...63]
    CMP #0x21 VA       ; Compare all elements of vector A against 17.  Your array is 17 elements.
    CPY #0x00005678 R1 ; Write #0x00005678 to R1, this is the address you want to read.
    LODLE R1 VA        ; In every case where the element in A was less than or equal to 17 (indexes 0...17),
                       ; load from memory into vector A.