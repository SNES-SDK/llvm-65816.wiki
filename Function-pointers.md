Function pointers must point to functions with the farcall calling convention.

## Local function pointers
For this we'd have five bytes in global RAM. The first byte is always 0x5C (JML foo), and the rest is the address. Like this:

    _$Trampoline:
            .res 1                              ; always $5C (JML foo)
    _$TrampolineAddrL:
            .res 2
    _$TrampolineAddrH:
            .res 2

Then to do `some_fp()`, where some_fp is a local `void (*foo)()`, assuming 16-bit mode:

    lda     some_fp
    sta.l   _$TrampolineAddrL
    lda     some_fp+2
    sta.l   _$TrampolineAddrH
    jsl     _$Trampoline


## Global function pointers

Here we get a little wilder: the function pointer _itself_ is a trampoline. The least significant byte is a JML instruction and the rest is the function address.

    some_global_fp = some_func;
    some_global_fp();

This becomes (assuming 16-bit mode):

    ; some_global_fp = some_func;
    lda #(<some_func << 8) | $5c            ; $5C = JML foo
    sta some_global_fp
    lda #(^some_func << 8) | >some_func
    sta some_global_fp+2

    ; some_global_fp();
    jsl some_global_fp

So, as far as the compiler is concerned, there is no difference between calling a global function pointer and calling an ordinary farcall function.
