We should probably ensure that volatile memory cannot be written to more than is immediately apparent. Consider this code:

    volatile char * const SOME_REG = (char *)0x1234;

    void func()
    {
        SOME_REG += 2;
    }

This would be an OK implementation of foo's body:

    lda SOME_REG
    inc a
    inc a
    sta SOME_REG

But this would not:

    inc SOME_REG
    inc SOME_REG
