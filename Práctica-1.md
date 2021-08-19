;**************** Definitions**********************************
TEMP EQU             0x22
CONSTANT MASKL       = b'00001111’
CONSTANT MASKH       = b'11110000’
;*************************************************
ORG 0x000    ;vector de reset 
GOTO MAIN    ;goes to main program
INIT CLRF TRISD    ;output port
     SETF TRISB    ;input port
     RETURN

MAIN CALL INT



;**************** Definitions*********************************TEMP EQU             0x22CONSTANT MASK       = b'00000011’;*************************************************INITCLRFTRISD    ;output portSETFTRISB    ;input portRETURN    ;leaving initialization subroutineMAINCALL INITREAD_CODEMOVFPORTB, 0    ;PORTB data is moved into WREGANDLWMASK                   ;a mask preserves RB0 and RB1 onlyMOVWFTEMP    ;data stored in reg TEMPCALLLOOKUP_TABLEMOVWFPORTDGOTOREAD_CODELOOKUP_TABLEADDWFPCL, 1RETLW0x01RETLW0x02RETLW0x04RETLW0x08END                       ;end of program