Functions are free to clobber X and Y.

On function entry:
  * (FastROM ISR only) JML to the next instruction.
  * Clear the M and X flag (set full 16-bit mode), since this will be necessary for the SP decrement, and, in ISRs, the register pushes.
  * (ISR only) Push the A, X, Y, and DB registers. Pushes can be omitted for registers not used in the function if there are no function calls. Pushing DB can be omitted if no 16-bit absolute addressing is used *and* no near calls are made.
  * Push DP
  * TSC, TAX (puts stack pointer in A and X)
  * Decrement A by the size necessary to hold the stack frame
  * TCS, TCD (puts new stack pointer in SP and DP)
  * Push X (old stack pointer)
  * (farcall/ISR only) Set DB to PB. Can be omitted if no 16-bit absolute addressing is used *and* no near calls are made.

On function exit:
  * Clear X flag if for some reason it might not be clear
  * Pop X (old stack pointer)
  * TXS
  * Pop DP
  * (ISR only) The M and X flags are cleared and the DB, Y, X, and A registers are popped as necessary.
  * Return using RTS for nearcall, RTL for farcall, RTI for ISR

Return value:
  * Integers:
    * Lowest 16 bits stored in A
    * Highest 16 bits stored in Y
    * If the return value is 64-bit, then the upper 32 bits are stored on the stack, with the least significant bytes taking the place of the first parameter. This means at least 4 bytes of stack must be allocated for parameters, even if the function otherwise requires less (but only for functions that return 64-bit values).
    * M flag is set if the return type is 8-bit, clear otherwise
  * Booleans:
    * Same as above for now, but see "Carry flag for boolean result?" below
  * void:
    * M flag is undefined

Caller:
  * Push arguments on the stack, right to left
  * Call the function using JSR for nearcall and JSL for farcall
  * (farcall only) Set DB to PB (can be omitted if caller is farcall and uses no 16-bit addressing before RTL)

Initially we will only implement farcall, since nearcall is essentially an optimization.

In the rare case that a function takes no parameters, has no locals, and requires no temporaries, the stack frame can be omitted. This can be very useful for, say, an ISR where timing is critical. (Such an ISR might have only inline ASM as its body, or something trivial like a register poke.)

## FastROM ISRs

This section is only relevant for the SNES architecture.

An ISR can be declared as SlowROM or FastROM. SlowROM does nothing special. FastROM ISRs behave exactly like SlowROM ISRs, except a JML to the next instruction is added to the function prologue. This is because SNES ISRs are always executed in SlowROM space, so the JML will transfer execution to the FastROM mirror.

When the SNES arch is specified, ISRs are FastROM by default. To override this behavior, an ISR can be declared SlowROM instead. This is useful if the ISR's body is *extremely* small (only a couple of instructions) and the JML does not result in overall faster code.

## Overlapping stack frame optimization

This is an optimization to consider for the future; we're not gonna bother with it at first.

Space can be reserved on the stack frame in advance for passing arguments to callees instead of pushing them on the stack. The callee does not need to be aware of whether this optimization is being used; It Just Works(TM).

For example, say function `foo` calls some function `void bar(int, int, int, int)`. `foo` will reserve space for four ints at the end of its stack frame, instead of pushing them before calling `bar`.

Advantages:
  * Arguments can be constructed directly in their proper place on the stack for the next function call, instead of being constructed in a temporary that must be pushed again.
  * Eliminates the need to pop arguments off the stack after function calls.

Disadvantages:
  * If a function has a function call with a very large argument list, the stack space for that list must be reserved for the duration of the whole function.
  * Might be too complex or difficult to implement.

Other:
  * This optimization is not possible in functions that allocate arrays below the stack frame, but those are exceedingly rare anyway.
  * The optimization may have to be implemented partially (or not at all) if the stack frame would be too big with it but small enough without it.


## Carry flag for boolean result?

**Note:** This greatly complicates things and we'd be better off treating boolean return values the same way as everything else for now. But this is an optimization to consider for the future.

Rationale: It's more likely that the caller will check the result in an if statement or even ignore it than to stuff it into a variable, so checking the return value is faster; no comparison is necessary.

Note: The M flag is undefined on function exit; the caller is expected to know what it should be set to afterward.

Examples (function epilogues omitted for brevity):

        ; return foo == bar;
        lda foo
        cmp bar
        bne @false
        ; carry flag is already set
        rts
    @false:
        clc
        rts

        ; return foo >= bar;    // (uint16)
        lda foo
        cmp bar
        rts

        ; return foo < bar;     // (uint16)
        lda bar
        cmp foo
        rts

        ; return foo <= bar;    // (uint16)
        lda foo
        clc                     ; not SEC!
        sbc bar
        rts

(Note that the ASM examples all branch on false, not on true. This is because branching adds a cycle, so we assume the programmer is testing the case he expects to be more common.)

As you can see, the code would rarely be smaller or faster if we returned bools as integers. The equality test would be simpler, though:

    ; return foo == bar; (integer return value)
    lda foo
    sec
    sbc bar
    rts

However, remember the caller would still have to CMP the result against zero (or a dummy operation such as `and #$ff`) to evaluate the result.

On the off chance the caller does need the boolean result as a register, it can get it like this:

    jsr somefunc
    rep #$20                ; or sep, as appropriate for whatever code follows
    lda #0
    rol

And if we need to do the reverse, converting a boolean variable into the carry flag, we simply `cmp #1`.
