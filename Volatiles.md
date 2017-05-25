We should ensure that volatile memory cannot be written to more than is immediately apparent. Consider this code:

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

## What volatile does not mean

According to the CERT C Coding Standard [§ CON02.C](https://www.securecoding.cert.org/confluence/display/c/CON02-C.+Do+not+use+volatile+as+a+synchronization+primitive):

> many programmers mistakenly believe that volatile variables can correctly serve as synchronization primitives. Although the compiler is forbidden to reorder the sequence of reads and writes to a particular volatile variable, it may legally reorder these reads and writes with respect to reads and writes to other memory locations. This reordering alone is sufficient to make volatile variables unsuitable for use as synchronization primitives.

## Uses of volatile

* Hardware registers.
* Objects that can be accessed both inside and outside an interrupt handler. (This is a good reason to always mark hardware registers volatile even when they act like regular memory.)
* Objects that can be accessed from multiple threads. (Yes, multithreading can be done on the 65816 in the form of cooperative multitasking.)

## Miscellaneous

* [Volatiles Are Miscompiled, and What to Do about It](http://llvm.org/pubs/2008-10-EMSOFT-Volatiles.html)
