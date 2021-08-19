`;**************** Definitions**********************************
TEMP EQU             0x22
CONSTANT MASKL       = b'00001111’
CONSTANT MASKH       = b'11110000’
;*************************************************
ORG 0x000    ;vector de reset 
GOTO MAIN    ;goes to main program
INIT CLRF TRISD    ;output port
     SETF TRISB    ;input port
     RETURN

MAIN CALL INT`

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
