#Flag Registers
* R272-303(=FLAG0-FLAG32): Flag registers, use not advised

#Example:
    CPY   0x0 VA ; Fill vector A with 0s
    CPYLT 0x1 VA ; Set vector A to 1 wherever the less than flag is set to 1.  Now you have the flag vector!