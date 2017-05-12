Functions are free to clobber X and Y.

On function entry:
  * The M flag is cleared (16-bit accumulator), since this will be necessary for the SP decrement.
  * DP is pushed
  * SP is decremented by the size necessary to hold the stack frame
  * SP is transferred to DP
  * (farcall only) sets DB to PB (can be omitted if no 16-bit absolute addressing is used *and* no near calls are made)

On function exit:
  * DP is transferred to SP and DP is popped
  * uses RTS for nearcall, RTL for farcall

Return value:
  * Integers:
    * Lowest 16 bits stored in A
    * Highest 16 bits stored in X
    * M flag is set if the return type is 8-bit, clear otherwise
  * Booleans:
    * Same as above for now, but see "Carry flag for boolean result?" below

Caller:
  * pushes arguments on the stack, right to left
  * calls the function using JSR for nearcall and JSL for farcall
  * (farcall only) sets DB to PB (can be omitted if caller is farcall and uses no 16-bit addressing before RTL)

Initially we will only implement farcall, since nearcall is essentially an optimization.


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
