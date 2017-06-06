Throughout this example, we're going to assume pointers are near pointers for the sake of convenience.

Behold a typical implementation of strcpy:

    char *strcpy(char *restrict dest, const char *restrict src)
    {
        char *p = dest;
        while((*p++ = *src++) != '\0')
            ;
        return dest;
    }

How should it look when compiled? For giggles, let's see how wdc816cc translates the function body (passing in the -SOP flag for best optimization):

    ;    char *p = dest;
    ;    while((*p++ = *src++) != '\0')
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
    define i8* @strcpy(char*, char*)(i8* returned, i8* nocapture readonly) local_unnamed_addr #0 {
      br label %3

    ; <label>:3:                                      ; preds = %3, %2
      %4 = phi i8* [ %1, %2 ], [ %6, %3 ]
      %5 = phi i8* [ %0, %2 ], [ %8, %3 ]
      %6 = getelementptr inbounds i8, i8* %4, i16 1
      %7 = load i8, i8* %4, align 1
      %8 = getelementptr inbounds i8, i8* %5, i16 1
      store i8 %7, i8* %5, align 1
      %9 = icmp eq i8 %7, 0
      br i1 %9, label %10, label %3

    ; <label>:10:                                     ; preds = %3
      ret i8* %0
    }

(Note that %0 is dest, %1 is src, and %2 is a label pointing to the start of the function.)


Here's what an unoptimized, straight translation would look like:

    strcpy:
            [prologue here]

            sep     #$20
            ldx     %1
            stx     %4
            ldx     %0
            stx     %5
    %3:
            ldx     %4
            inx
            stx     %6
            lda     (%4)
            sta     %7
            ldx     %5
            inx
            stx     %8
            lda     %7
            sta     (%5)

            ; set up phi node for next iteration of loop
            ldx     %6
            stx     %4
            ldx     %8
            stx     %5

            lda     %7
            bne     %3

            rep     #$20
            lda     %0
            [epilogue here]
            rts

Quite an abomination compared to our hand-written version, isn't it? (Also, I lied about it being a straight translation: we've charitably already optimized use of the M flag.) How can we optimize this mess??


What if we start with a "lower intermediate" representation instead?

movb = move byte; movw = move word; destination operands are rightmost


    strcpy:
            [prologue here]

            movw    %1, %4
            movw    %0, %5
    %3:
            addw    %4, 1, %6
            movb    (%4), %7
            addw    %5, 1, %8
            movb    %7, (%5)

            ; set up phi node for next iteration of loop
            movw    %6, %4
            movw    %8, %5

            cmpb    %7, 0
            beq     %3

            movw    %0, a
            [epilogue here]
            rts

So far just an ASM-like dressing-up of the LLVM IR.

Since we have decided that index registers should be 16-bit at all times, we know that byte operations are going to have to go through A:

    strcpy:
            [prologue here]

            movw    %1, %4
            movw    %0, %5
    %3:
            addw    %4, 1, %6
            movb    (%4), a
            movb    a, %7
            addw    %5, 1, %8
            movb    %7, a
            movb    a, (%5)

            ; set up phi node for next iteration of loop
            movw    %6, %4
            movw    %8, %5

            movb    %7, a
            cmpb    a, 0
            beq     %3

            movw    %0, a
            [epilogue here]
            rts

With some minor reordering, we can eliminate %6 and %8, since their only use is to be stuffed back into %4 and %5:

    strcpy:
            [prologue here]

            movw    %1, %4
            movw    %0, %5
    %3:
            movb    (%4), a
            movb    a, %7
            addw    %4, 1, %4
            movb    %7, a
            movb    a, (%5)
            addw    %5, 1, %5

            movb    %7, a
            cmpb    a, 0
            beq     %3

            movw    %0, a
            [epilogue here]
            rts

Let's look at %4 and %5. What operations do we do with them? (Let's use "%this" to refer to the variables in question)
  * movw var, %this
  * movw a, (%this)
  * movw (%this), a
  * addw %this, 1, %this (i.e., in-place increment)

Hey, all of these operations can be done with index registers! So let's replace %4 with X and %5 with Y:

    strcpy:
            [prologue here]

            movw    %1, x
            movw    %0, y
    %3:
            movb    (x), a
            movb    a, %7
            incw    x
            movb    %7, a
            movb    a, (y)
            incw    y

            movb    %7, a
            cmpb    a, 0
            beq     %3

            movw    %0, a
            [epilogue here]
            rts

We can eliminate %7, since all its reads are to a register that already holds its value:

    strcpy:
            [prologue here]

            movw    %1, x
            movw    %0, y
    %3:
            movb    (x), a
            incw    x
            movb    a, (y)
            incw    y

            cmpb    a, 0
            beq     %3

            movw    %0, a
            [epilogue here]
            rts

Now let's rewrite this in traditional syntax:

    strcpy:
            [prologue here]

            ldx     %1
            ldy     %0
    %3:
            sep     #$20
            lda     $0000,x
            inx
            sep     #$20
            sta     $0000,y
            iny

            sep     #$20
            cmp     #0
            beq     %3

            rep     #$20
            lda     %0
            [epilogue here]
            rts

...and after hoisting the first SEP out of the loop and removing the redundant ones, the compiled function is the same as the hand-written one.


This is admittedly a pretty simple test case; we didn't have to worry about register spilling. We also kind of magically knew which order to do our simplifications in. Nonetheless, I think this is a step in the right direction for figuring out how our backend is supposed to produce good code.
