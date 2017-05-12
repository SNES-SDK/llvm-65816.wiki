For this we'd have five bytes in RAM. The first byte is always 0x5C (JML foo), and the rest is the address. Like this:

    _$Trampoline:
            .res 1                              ; always $5C (JML foo)
    _$TrampolineAddrL:
            .res 2
    _$TrampolineAddrH:
            .res 2


Then to do somefunc(), where somefunc is void (*foo)():

    lda     somefunc
    sta.l   TrampolineAddrL
    lda     somefunc+2
    sta.l   TrampolineAddrH
    jsl     Trampoline
