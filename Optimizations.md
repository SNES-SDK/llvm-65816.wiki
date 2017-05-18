Any coding tricks for producing fast code go here.

## Bitwise operations

* XBA can be used to shift or rotate by 8 bits.
* Shifting left e.g. 14 bits is the same as rotating right 2 bits and masking off the other bits.
* `if((foo & mask) == (bar & mask))` can be optimized to `if((foo ^ bar) & mask)` (maybe LLVM does this already?)
* TRB and TSB are faster than using AND and OR for local and near global variables.
* You can check the two highest bits of a variable using `BIT foo` and checking the N and/or V flags. BIT doesn't support long addressing, but `LDA foo` (or LDX or LDY) can still be used to check the high bit via the N flag at the expense of clobbering a register.
  * With these tricks, only the most significant byte needs to be checked unless the variable is marked volatile (in which case it may be an MMIO operation and the full value should be read). This means, for instance, when checking a non-volatile word, we may not have to change the M flag, though it may be advantageous to do so anyway if it's followed by 8-bit code.

### Sign extension

Here we assume M starts in 8-bit mode.

            ; Fast way to sign-extend
            rep     #$20                        ; 16-bit M
            and     #$00ff
            bit     #$0080
            beq     @positive
            ora     #$ff00
    @positive:

            ; Small way to sign-extend
            asl                                 ; Put sign bit in carry flag
            ror
            xba
            lda     #0
            bcc     @positive
            dec     a
    @positive:
            xba
            rep     #$20


## Miscellaneous

* The direct page is faster when aligned to a 256-byte boundary, so we might want a compiler switch to always increment/decrement the stack by 256.
  * But be careful: common subexpression elimination can possibly create large call stacks if it moves subexpressions to subroutines!
* `lda foo; inc a; inc a; sta foo` is faster than `inc foo; inc foo` in 16-bit mode.
* Use the PEA instruction to push 16-bit immediates on the stack. (The value is always 16-bit regardless of the M flag.)
* Use the PEI instruction to push 16-bit local variables onto the stack. (Same caveat.)
* Some optimization tricks here: http://6502org.wikidot.com/software
* It's generally faster to call the first function in a vtable than any of the other functions (since Y is likely to already be 0 after getting the vtable pointer). That's unlikely to be the destructor, so we might want to make sure the destructor is *not* the first entry in the vtable if there are other virtual members.
