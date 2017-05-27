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

    #define SOME_REG (volatile char *)0x1234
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


## A pitfall

Something to keep in mind for our SDK design...

Picture this SNES code:

    buf[0] = 0x47;
    DMAP0 = 0x01;
    BBAD0 = 0x18;
    A1T0 = __get_low_addr(buf);
    A1B0 = __get_bank(buf);
    DAS0 = buf_len;
    MDMAEN = 0x01;

Assume all the hardware regs are volatile, but buf is not volatile. Since volatile does not imply a memory barrier, the compiler is free to move buf[0] until after MDMAEN. Disastrous!

An obvious workaround is to just make buf volatile, but that would hurt optimization of all accesses to it, not just the specific one that can cause trouble.

The correct solution is to use a memory barrier before the MDMAEN write:

    buf[0] = 0x47;
    DMAP0 = 0x01;
    BBAD0 = 0x18;
    A1T0 = __get_low_addr(buf);
    A1B0 = __get_bank(buf);
    DAS0 = buf_len;
    barrier();
    MDMAEN = 0x01;

The barrier macro can be defined as:

    #define barrier() __asm__ __volatile__("": : :"memory")

The Linux kernel uses this macro for clang and GCC.


## References
* [Volatiles Are Miscompiled, and What to Do about It](http://llvm.org/pubs/2008-10-EMSOFT-Volatiles.html)
