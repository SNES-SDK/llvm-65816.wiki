Throughout this example, we're going to assume pointers are near pointers for the sake of convenience.

Behold a typical implementation of strcpy:

    char *strcpy(char *restrict dest, const char *restrict src)
    {
        char *p = dest;
        while ((*p++ = *src++) != '\0')
            ;
        return dest;
    }

How should it look when compiled? For giggles, let's see how wdc816cc translates the function body (passing in the -SOP flag for best optimization):

    ;    char *p = dest;
    ;    while ((*p++ = *src++) != '\0')
    p_1 set 0
        lda <L2+dest_0
        sta <L3+p_1
    L10001:
        lda <L3+p_1
        sta <R0
        inc <L3+p_1
        lda <L2+src_0
        sta <R1
        inc <L2+src_0
        sep #$20
        longa   off
        lda (<R1)
        sta (<R0)
        rep #$20
        longa   on
        lda (<R1)
        and #$ff
        bne L10001
    ;        ;
    ;    return dest;
        lda <L2+dest_0

This is pretty bad. There's no use of index registers. The equality comparison apparently entails a promotion to int. There are two accumulator size toggles in the loop. The `lda (<R1)` before the `and #$ff` is also redundant. Clearly, there's much to improve on here.

Here's a hand-written ASM version as something to shoot for:

    strcpy:
            [prologue here]

            sep     #$20
            ldx     @src
            ldy     @dest
    @loop:
            lda     $0000,x
            inx
            sta     $0000,y
            iny
            cmp     #0
            bne     @loop

            rep     #$20
            lda     @dest
            [epilogue here]
            rts

(We can eliminate the `cmp #0` by decrementing X and Y before the loop, and then incrementing them before the LDA in the loop... but let's keep things easy for now. Besides, this is quite acceptable even if not ideal.)

Now let's compile the C function with clang and look at the LLVM IR output. It produces something like this when you pass in -O3:

    ; Function Attrs: norecurse nounwind uwtable
    define i8* @strcpy(i8* noalias returned %dest, i8* noalias nocapture readonly %src) local_unnamed_addr #0 {
    entry:
      br label %while.cond

    while.cond:                                       ; preds = %while.cond, %entry
      %src.addr.0 = phi i8* [ %src, %entry ], [ %incdec.ptr, %while.cond ]
      %p.0 = phi i8* [ %dest, %entry ], [ %incdec.ptr1, %while.cond ]
      %incdec.ptr = getelementptr inbounds i8, i8* %src.addr.0, i16 1
      %0 = load i8, i8* %src.addr.0, align 1, !tbaa !2
      %incdec.ptr1 = getelementptr inbounds i8, i8* %p.0, i16 1
      store i8 %0, i8* %p.0, align 1, !tbaa !2
      %cmp = icmp eq i8 %0, 0
      br i1 %cmp, label %while.end, label %while.cond

    while.end:                                        ; preds = %while.cond
      ret i8* %dest
    }


Here's what an unoptimized, straight translation would look like:

    strcpy:
            [prologue here]

            sep     #$20
            ldx     %src
            stx     %src.addr.0
            ldx     %dest
            stx     %p.0
    while.cond:
            ldx     %src.addr.0
            inx
            stx     %incdec.ptr
            lda     (%src.addr.0)
            sta     %0
            ldx     %p.0
            inx
            stx     %incdec.ptr1
            lda     %0
            sta     (%p.0)

            ; set up phi node for next iteration of loop
            ldx     %incdec.ptr
            stx     %src.addr.0
            ldx     %incdec.ptr1
            stx     %p.0

            lda     %0
            bne     while.cond

            rep     #$20
            lda     %dest
            [epilogue here]
            rts

Quite an abomination compared to our hand-written version, isn't it? (Also, I lied about it being a straight translation: we've charitably already optimized use of the M flag.) How can we optimize this mess??


What if we start with a "lower intermediate" representation instead?

movb = move byte; movw = move word; destination operands are rightmost


    strcpy:
            [prologue here]

            movw    %src, %src.addr.0
            movw    %dest, %p.0
    while.cond:
            addw    %src.addr.0, 1, %incdec.ptr
            movb    (%src.addr.0), %0
            addw    %p.0, 1, %incdec.ptr1
            movb    %0, (%p.0)

            ; set up phi node for next iteration of loop
            movw    %incdec.ptr, %src.addr.0
            movw    %incdec.ptr1, %p.0

            cmpb    %0, 0
            beq     while.cond

            movw    %dest, a
            [epilogue here]
            rts

So far just an ASM-like dressing-up of the LLVM IR.

Since we have decided that index registers should be 16-bit at all times, we know that byte operations are going to have to go through A:

    strcpy:
            [prologue here]

            movw    %src, %src.addr.0
            movw    %dest, %p.0
    while.cond:
            addw    %src.addr.0, 1, %incdec.ptr
            movb    (%src.addr.0), a
            movb    a, %0
            addw    %p.0, 1, %incdec.ptr1
            movb    %0, a
            movb    a, (%p.0)

            ; set up phi node for next iteration of loop
            movw    %incdec.ptr, %src.addr.0
            movw    %incdec.ptr1, %p.0

            movb    %0, a
            cmpb    a, 0
            beq     while.cond

            movw    %dest, a
            [epilogue here]
            rts

With some minor reordering, we can eliminate %incdec.ptr and %incdec.ptr1, since their only use is to be stuffed back into %src.addr.0 and %p.0:

    strcpy:
            [prologue here]

            movw    %src, %src.addr.0
            movw    %dest, %p.0
    while.cond:
            movb    (%src.addr.0), a
            movb    a, %0
            addw    %src.addr.0, 1, %src.addr.0
            movb    %0, a
            movb    a, (%p.0)
            addw    %p.0, 1, %p.0

            movb    %0, a
            cmpb    a, 0
            beq     while.cond

            movw    %dest, a
            [epilogue here]
            rts

Let's look at %src.addr.0 and %p.0. What operations do we do with them? (Let's use "%this" to refer to the variables in question)
  * movw var, %this
  * movw a, (%this)
  * movw (%this), a
  * addw %this, 1, %this (i.e., in-place increment)

Hey, all of these operations can be done with index registers! So let's replace %src.addr.0 with X and %p.0 with Y:

    strcpy:
            [prologue here]

            movw    %src, x
            movw    %dest, y
    while.cond:
            movb    (x), a
            movb    a, %0
            incw    x
            movb    %0, a
            movb    a, (y)
            incw    y

            movb    %0, a
            cmpb    a, 0
            beq     while.cond

            movw    %dest, a
            [epilogue here]
            rts

We can eliminate %0, since all its reads are to a register that already holds its value:

    strcpy:
            [prologue here]

            movw    %src, x
            movw    %dest, y
    while.cond:
            movb    (x), a
            incw    x
            movb    a, (y)
            incw    y

            cmpb    a, 0
            beq     while.cond

            movw    %dest, a
            [epilogue here]
            rts

Now let's rewrite this in more traditional syntax:

    strcpy:
            [prologue here]

            ldx     @src
            ldy     @dest
    @while_cond:
            sep     #$20
            lda     $0000,x
            inx
            sep     #$20
            sta     $0000,y
            iny

            sep     #$20
            cmp     #0
            beq     @while_cond

            rep     #$20
            lda     @dest
            [epilogue here]
            rts

...and after hoisting the first SEP out of the loop and removing the redundant ones, the compiled function is the same as the hand-written one.


This is admittedly a pretty simple test case; we didn't have to worry about register spilling. We also kind of magically knew which order to do our simplifications in. Nonetheless, I think this is a step in the right direction for figuring out how our backend is supposed to produce good code.
