As far as I (Kef) can tell, C volatiles and LLVM volatiles can be considered the same.

## Volatile basics

Volatile is used for:
  * Hardware registers.
  * Objects that can be accessed both inside and outside an interrupt handler. (This is a good reason to always mark hardware registers volatile even when they act like regular memory.)
  * Objects that can be accessed from multiple threads. (Yes, multithreading can be done on the 65816 in the form of cooperative multitasking.)

According to the LLVM docs:

>The optimizers must not change the number of volatile operations or change their order of execution relative to other volatile operations. The optimizers may change the order of volatile operations relative to non-volatile operations.

We assume the same goes for back ends.


## Read-modify-write operations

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

This incidentally makes it a pain to do something like (foo >> 3) where foo is a volatile uint64_t. You pretty much have to put the whole damn thing into a temporary, do the operation on it, then write it back.

## What volatile does not mean

According to the CERT C Coding Standard [§ CON02.C](https://www.securecoding.cert.org/confluence/display/c/CON02-C.+Do+not+use+volatile+as+a+synchronization+primitive):

> many programmers mistakenly believe that volatile variables can correctly serve as synchronization primitives. Although the compiler is forbidden to reorder the sequence of reads and writes to a particular volatile variable, it may legally reorder these reads and writes with respect to reads and writes to other memory locations. This reordering alone is sufficient to make volatile variables unsuitable for use as synchronization primitives.


## Miscellaneous

* [Volatiles Are Miscompiled, and What to Do about It](http://llvm.org/pubs/2008-10-EMSOFT-Volatiles.html)
