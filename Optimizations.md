Any coding tricks for producing fast code go here.

## Flag and register tracking

Flag tracking keeps track of the state of the M and C flags. At any point, the state of each flag is set, clear, or undefined.

The M flag is by far the most important one to track, because every instruction that use of the accumulator requires the accumulator to be a set size. Thus, we emit a SEP or REP instruction before every accumulator operation, which this optimization pass is intended to strip if it's redundant.

C flag optimization is not nearly as important, but still beneficial. We know, for example, that if a block can be reached only by a BCC instruction, that the carry flag will be clear. Thus, we can use ADC without having to use CLC first. Likewise, if it can be reached only by a BCS instruction, then we can add 45 by using `ADC #44` instead of `CLC; ADC #45`.

Tracking the N and Z flags might not be necessary, because the only use would be to optimize away comparison instructions, which might be handled by other means.

Register tracking means we remember what's held in each register. For example, we can remove an `LDA foo` statement if foo is already in A, or replace it with `TXA` if foo is not in A but it is in X.


## Bitwise operations

* XBA can be used to shift or rotate by 8 bits.
* Shifting left e.g. 14 bits is the same as rotating right 2 bits and masking off the other bits.
* `if((foo & mask) == (bar & mask))` can be optimized to `if((foo ^ bar) & mask)` (maybe LLVM does this already?)
* `LDA #$00FF; TRB foo` is smaller and faster than `LDA foo; AND #$00FF; STA foo`. The same goes for TSB and ORA. However, the long version is better if the result of the operation needs to be in the accumulator afterward, and it's the only possible sequence if long addressing is needed.
* You can check the two highest bits of a variable using `BIT foo` and checking the N and/or V flags. BIT doesn't support long addressing, but `LDA foo` (or LDX or LDY) can still be used to check the high bit via the N flag at the expense of clobbering a register.
  * With these tricks, only the most significant byte needs to be checked unless the variable is marked volatile (in which case it may be an MMIO operation and the full value should be read). This means, for instance, when checking a non-volatile word, we may not have to change the M flag, though it may be advantageous to do so anyway if it's followed by 8-bit code.
* `(some_chars[i+1] << 8) | some_chars[i]` and `(some_chars[i+1] << 8) + some_chars[i]` should both resolve into simple 16-bit reads. `(some_chars[i] << 8) | some_chars[i+1]` should be a 16-bit read followed by XBA.
* Testing the most or least significant bit of the accumulator is done most efficiently with ASL/LSR, so long as clobbering the accumulator is OK.
  * An if/else-if chain where each condition tests the next bit can be replaced with a series of shifts in this manner. However, such a chain may be hard to detect, and it still clobbers the accumulator.

### Shifting a 32-bit value left by 8

There are of course lots of other operations like this; we're only singling this out as an example.

If we're in 16-bit mode:

```
lda     var+1                   ; 5 cycles
sta     var+2                   ; 5 cycles
lda     var                     ; 5 cycles
xba                             ; 3 cycles
and     #$00ff                  ; 3 cycles
sta     var                     ; 5 cycles
```

Total: 26 cycles.

If we're in 8-bit mode:

```
lda     var+2                   ; 4 cycles
sta     var+3                   ; 4 cycles
lda     var+1                   ; 4 cycles
sta     var+2                   ; 4 cycles
lda     var                     ; 4 cycles
sta     var+1                   ; 4 cycles
stz     var                     ; 4 cycles
```

28 cycles.

If M is set, we only miss one cycle by doing `rep #$20` and doing the 16-bit sequence, so it may be easiest to simply emit that sequence and let the optimizer strip the REP when it's unnecessary. Of course, if the next operation after the shift is 8-bit, then using the 8-bit sequence is 4 cycles faster because we don't have to `sep #$20` after the shift is complete (or more likely we'll emit it but the optimizer will strip it). But perhaps that's something for us to worry about much later.

### Bit shifting by a variable amount

When we have something like `foo << 2`, we can simply emit the optimal code for shifting the variable by two. But what if we have `foo << bar`?

There are two options here: a loop; or a jump or call table. The loop is simple and obvious enough, and it may be the best solution when foo is an 8-bit value:

        lda foo
        ldx bar
        beq @no_shift
    @loop:
        lsr
        dex
        bne @loop
    @no_shift:

In the worst case, assuming the program is standard conformant (and therefore bar is < 8), the loop iterates 7 times, taking 48 cycles. But what if foo is 16-bit and the shift count is 15? The loop body will take 104 cycles! A call table is faster:

        lda bar
        asl                 ; convert to 16-bit table index
        tax
        lda foo
        jsr (call_tbl,x)

    Shift16BitAccLeftBy15:
        lsr
        ror
        and #$8000
        rts

...about 33 cycles for the whole shebang. But this doesn't range-check the shift count, and the program will branch to nowhere if the shift count is out of range. The C standard permits this, and clang can guard against it with the appropriate sanitizer, but it can still be an unpleasant, hard-to-debug surprise. It's also pretty slow for small shift counts like 1 or 2 where the loop would be more efficient, but the shift count doesn't have to be too large for it to even out.

Here's what a jump table solution might look like:

        lda bar
        asl                 ; convert to 16-bit table index
        tax
        lda foo
        jmp (jump_tbl,x)

    ; Notice we fall through
    Shift16BitAccLeftBy15:
        asl
    Shift16BitAccLeftBy14:
        asl
    Shift16BitAccleftBy13:
        asl
    ; etc.

This time a 15-bit shift takes 50 cycles, but a 1-bit shift takes only 22. Again, there's no range checking. It's far less space-efficient than the call table if such operations are used more than once, and doesn't save that many cycles for short shifts (the call table version is only 8 cycles slower for a 1-bit shift), so the call table might be generally better.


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


## Smart loops

For these examples, assume loop unrolling is turned off.

### For loop counters

Suppose we have a loop of the form `for (int8_t i = 0; i < 10; i++)`. There are several possible optimizations:
  * If it can be proven `i` will never be assigned a negative value inside the loop's body, it can be converted into a uint8_t or even a uint16_t. (If `-fstrict-overflow` is set, a variable overflowing from positive to negative is undefined, so in that case we don't have to worry about that at all. Whether signed overflow is allowed or not is made explicit in LLVM IR using the "nsw" keyword.)
  * If `i` is converted to an unsigned type and an index register is free, that register can be used for the counter.
  * If `i` is not accessed inside the loop body, then the loop can be changed to count down instead of up, saving a compare instruction.
  * Even if `i` is accessed inside the loop body, the loop can be modified to count down instead of up if it is only used as an index into a nonvolatile array and there are no side effects.

An example of the last one:

    for(unsigned i = 0; i < 10; i++) {
        foo[i] = 0;
    }

Assuming `foo` is a nonvolatile char array, this should ideally compile to something like:

            ; Assume M is set to 16-bit mode
            ldx #8
    @loop:
            stz foo,x
            dex
            dex
            bpl @loop

This is permissible because of C's as-if rule: the code still behaves "as if" the compiler had compiled it the way the programmer wrote it. Because the array is nonvolatile, we can safely ignore the possibility that, say, an interrupt handler will peek at the array in the middle of the loop.

But this optimization is not possible with this code:

    for(unsigned i = 0; i < 10; i++) {
        foo[i] = 0;
        some_func();
    }

...because `some_func` might expect `foo` to be written to in ascending order.

### Pointer increments

Suppose we have this function, and both pointers are far pointers, and we limit arrays to 64 KB:

    void copy_string(char *dest, const char *src)
    {
        while(*dest++ = *src++)                 // Note assignment, not equality
            ;
    }

(This is not quite the same as strcpy because strcpy returns a `char *`. We're returning void for the sake of example.)

It's cheaper to increment an index register than a pointer, so the loop should ideally compile to:

            ldy #-1
    @loop:
            iny
            lda [src],y
            sta [dest],y
            bne @loop

Incidentally, if the pointers are near pointers instead of far pointers, nothing too special is necessary, since we already use the index registers as our pointers:

            ldx src
            dex
            ldy dest
            dey
    @loop:
            inx
            iny
            lda $0000,x
            sta $0000,y
            bne @loop


## Fixing increment/decrements after instcombine

LLVM's instcombine pass coalesces increments and decrements. For example, this code:

```C
foo(bar++);
foo(bar++);
foo(bar);
```

Compiles as if it were written like this:

```C
foo(bar);
foo(bar+1);
foo(bar+2);
```

In LLVM IR, it looks like this:

```
%2 = add i16 %0, 1
tail call void @foo(unsigned short)(i16 zeroext %0)
%3 = add i16 %0, 2
tail call void @foo(unsigned short)(i16 zeroext %2)
tail call void @foo(unsigned short)(i16 zeroext %3)
```

This is obviously very bad on 65816, so we need to add another pass to undo this. On the upside, this also means that the second version will automatically be optimized into the first version.

Note that this happens whether the incremented object is a scalar value or a pointer, meaning that we need to handle `add`, `sub`, and `getelementptr`.


## Direct page alignment

The direct page is faster when aligned to a 256-byte boundary, so we could have a compiler switch to always increment/decrement the stack by 256.

Benefits:
  * Direct page accesses become a cycle faster than absolute addressing again.
  * Functions automagically pop their arguments off the stack when they clean up their stack frames.
    * But the overlapping stack frames optimization (which is incompatible with this) makes that usually unnecessary anyway.

Disadvantages:
  * Huge stack usage! 4 KB of stack only gets us a maximum call depth of 16, though that may be plenty for software that doesn't use recursion.
  * Common subexpression elimination can create large call stacks if it moves subexpressions to subroutines, so these optimizations might not play well together.
  * We can't use the overlapping stack frames optimization. This might significantly reduce our gains, since we have to explicitly push things onto the stack before calling a function.
  * This optimization is incompatible with dynamic stack allocation.
  * We can't push things onto the stack to preserve them across function calls.
  * We'd need a different calling convention.

Other:
  * Tail call optimization would be trivial and help take the edge off.

It's looking like this idea isn't even worth bothering with, but I'm documenting it to explain why not, and also in case there might be a way to make it work.

## Pitfalls

* You definitely don't want the compiler to [replace the implementation of memset with a call to memset](https://dbittman.github.io/posts/fighting-with-your-compiler.html).

## Miscellaneous

* `lda foo; inc a; inc a; sta foo` is faster than `inc foo; inc foo` in 16-bit mode.
* Use the PEA instruction to push 16-bit immediates on the stack. (The value is always 16-bit regardless of the M flag.)
* Use the PEI instruction to push 16-bit local variables onto the stack. (Same caveat.)
* Some optimization tricks here: http://6502org.wikidot.com/software
* It's generally faster to call the first function in a vtable than any of the other functions (since Y is likely to already be 0 after getting the vtable pointer). That's unlikely to be the destructor, so we might want to make sure the destructor is *not* the first entry in the vtable if there are other virtual members.
* A fast way to dereference a near pointer is to just stuff it in X or Y and do `lda $0000,x`.
* MVN/MVP can replace some memset and memcpy calls (and their equivalent manual loops). Note that the array must be nonvolatile, or else it could be MMIO and the trick would not have the desired result, and note also that the array must not cross bank boundaries.
* If inlining is enabled, a module-local function (static or anon-namespaced), whether declared inline or not, should *always* be inlined if its address is never taken and it's only called in one place, so long as the caller and callee reside in the same segment.
* [A few tricks at codebase64](http://codebase64.org/doku.php?id=base:6502_6510_maths) (for 6502, but some techniques can be adapted to 16-bit)
* Obviously, CLC can be omitted before ADC if the carry is known to be clear. Less obviously, if carry is known to be set, and ADC's addressing mode is immediate, you can leave the carry set and add 1 less. This will however change the carry flag if the original addend is 0, or the overflow flag if the original addend is 0x80 (in 8-bit mode) or 0x8000 (in 16-bit mode), so don't do this optimization in these cases unless it's safe. These optimizations also apply to SBC (leaving carry clear and adding 1 to the subtrahend) with similar edge cases.
* A BRA to skip a one-byte instruction can be replaced with a WDM instruction, if we don't mind breaking compatibility with hypothetical future expansions to the 65816 instruction set.
* Fast negation: `eor #$ffff; clc; adc #1`. (And, as usual, the `clc` can be omitted if carry is known to be clear; or, if it's known to be set, we can do `adc #0` instead.)
* We may prefer to emit `ora #0` instead of `cmp #0` to check for zero. The reason is `cmp #0` alters the carry flag, but `ora #0` does not, so a sequence like `lda #foo; ora #0; beq somewhere" can be optimized to simply `lda #foo; beq somewhere" without having to prove that the carry flag is unused. Unfortunately, I can think of no similar replacement for `cpx #0` or `cpy #0`; we could possibly define MachineInstrs that have the same semantics but leave the carry flag undefined, so the optimizer will know to optimize them away, or to convert them to CPX/CPY if they cannot be optimized away.
