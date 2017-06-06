Let's examine this function (pointers are near, size_t is 16-bit):

    #include <stddef.h>

    void interleave(char *restrict out,
                    const char *restrict in1,
                    const char *restrict in2,
                    size_t size)
    {
        for (size_t i = 0; i < size; i++) {
            *out++ = in1[i];
            *out++ = in2[i];
        }
    }

As you can see, all it does is interleave in1 and in2 such that `out == {in1[0], in2[0], in1[1], in2[1], ...}`.

First, let's hand-write the ASM equivalent to get an idea of what we're shooting for:

            ldy     #0
            cpy     @size
            beq     @skip
            sep     #$20
            ldx     @out
    @loop:
            lda     (@in1),y
            sta     $0000,x
            inx
            lda     (@in2),y
            sta     $0000,x
            inx
            iny
            cpy     @size
            blt     @loop
    @skip:

We could eliminate the CPY in the loop by counting downward instead of upward, but let's not worry about that.


clang's LLVM IR output for the C code should look something like:

    ; Function Attrs: norecurse nounwind
    define void @interleave(i8* noalias nocapture %out, i8* noalias nocapture readonly %in1, i8* noalias nocapture readonly %in2, i16 %size) local_unnamed_addr #0 {
    entry:
      %cmp8 = icmp eq i16 %size, 0
      br i1 %cmp8, label %for.cond.cleanup, label %for.body.preheader

    for.body.preheader:                               ; preds = %entry
      br label %for.body

    for.cond.cleanup.loopexit:                        ; preds = %for.body
      br label %for.cond.cleanup

    for.cond.cleanup:                                 ; preds = %for.cond.cleanup.loopexit, %entry
      ret void

    for.body:                                         ; preds = %for.body.preheader, %for.body
      %i.010 = phi i16 [ %inc, %for.body ], [ 0, %for.body.preheader ]
      %out.addr.09 = phi i8* [ %incdec.ptr2, %for.body ], [ %out, %for.body.preheader ]
      %arrayidx = getelementptr inbounds i8, i8* %in1, i16 %i.010
      %0 = load i8, i8* %arrayidx, align 1, !tbaa !3
      %incdec.ptr = getelementptr inbounds i8, i8* %out.addr.09, i16 1
      store i8 %0, i8* %out.addr.09, align 1, !tbaa !3
      %arrayidx1 = getelementptr inbounds i8, i8* %in2, i16 %i.010
      %1 = load i8, i8* %arrayidx1, align 1, !tbaa !3
      %incdec.ptr2 = getelementptr inbounds i8, i8* %out.addr.09, i16 2
      store i8 %1, i8* %incdec.ptr, align 1, !tbaa !3
      %inc = add nuw i16 %i.010, 1
      %exitcond = icmp eq i16 %inc, %size
      br i1 %exitcond, label %for.cond.cleanup.loopexit, label %for.body
    }

(This is based on its output for ARM, with sizes to match the 65816's. The LLVM IR produced for x86-64 isn't as suitable.)

First in high-level assembly, like we did for strcpy:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, %i.010
            movw    %out, %out.addr.09
    for.body:
            getp    %in1+%i.010, %arrayidx
            movb    (%arrayidx), %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, (%out.addr.09)
            getp    %in2+%i.010, %arrayidx1
            movb    (%arrayidx1), %1
            getp    %out.addr.09+2, %incdec.ptr2
            movb    %1, (%incdec.ptr)
            addw    %i.010, 1, %inc

            ; phi nodes for loop iteration
            movw    %inc, %i.010
            movw    %incdec.ptr2, %out.addr.09

            cmpw    %inc, %size
            bne     for.body
    for.cond.cleanup:

I translated the getelementptr's a little differently than I did last time. For example, instead of writing this:

            addw    %in1, %i.010, %arrayidx

I wrote this:

            getp    %in1+%i.010, %arrayidx

GETP just means getelementptr. Using GETP instead of ADDW doesn't change the basic logic, but rather it signals that the result (here %arrayidx) is an array index or pointer rather than an ordinary sum. The reason for this should become apparent soon.

This function didn't look much more complicated than strcpy, but we have our work cut out for us here! There's some strange stuff going on with these pointers and arrays. Let's start the way we did last time, moving bytes through A:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, %i.010
            movw    %out, %out.addr.09
    for.body:
            getp    %in1+%i.010, %arrayidx
            movb    (%arrayidx), a
            movb    a, %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            getp    %in2+%i.010, %arrayidx1
            movb    (%arrayidx1), a
            movb    a, %1
            getp    %out.addr.09+2, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            addw    %i.010, 1, %inc

            ; phi nodes for loop iteration
            movw    %inc, %i.010
            movw    %incdec.ptr2, %out.addr.09

            cmpw    %inc, %size
            bne     for.body
    for.cond.cleanup:

Now simplify a couple of our getp's, using an indirect+offset addressing mode:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, %i.010
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+%i.010), a
            movb    a, %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+%i.010), a
            movb    a, %1
            getp    %out.addr.09+2, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            addw    %i.010, 1, %inc

            ; phi nodes for loop iteration
            movw    %inc, %i.010
            movw    %incdec.ptr2, %out.addr.09

            cmpw    %inc, %size
            bne     for.body
    for.cond.cleanup:

Simplify away %inc:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, %i.010
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+%i.010), a
            movb    a, %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+%i.010), a
            movb    a, %1
            getp    %out.addr.09+2, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            incw    %i.010
            movw    %incdec.ptr2, %out.addr.09

            cmpw    %i.010, %size
            bne     for.body
    for.cond.cleanup:

%i.010 is now a good candidate for being replaced with the Y register. X wouldn't be as good, because it doesn't have the indirect+offset addressing mode. Let's try it:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+y), a
            movb    a, %1
            getp    %out.addr.09+2, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            incw    y
            movw    %incdec.ptr2, %out.addr.09

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

There's now the thorny matter of %indec.ptr2. According to the original logic, it really ought to be set to %incdec.ptr+1, but instead it's set to %out.addr.09+2. That works fine for modern architectures, but not for us; we don't have a (foo+2) addressing mode! We can prove that %out.addr.09+2 is equivalent to %incdec.ptr+1 -- but ideally, we'd not let LLVM generate such nonsense in the first place. (Since it doesn't at -O0, there must be some pass that's inserting it at -O1 or above.) Whatever the means, let's assume the substitution has been made:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            getp    %out.addr.09+1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+y), a
            movb    a, %1
            getp    %incdec.ptr+1, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            incw    y
            movw    %incdec.ptr2, %out.addr.09

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

Now let's replace the remaining getp's with addw's:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            addw    %out.addr.09, 1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+y), a
            movb    a, %1
            addw    %incdec.ptr, 1, %incdec.ptr2
            movb    %1, a
            movb    a, (%incdec.ptr)
            incw    y
            movw    %incdec.ptr2, %out.addr.09

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

We notice that %incdec.ptr and %incdec.ptr2 can be merged with a little reordering:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            addw    %out.addr.09, 1, %incdec.ptr
            movb    %0, a
            movb    a, (%out.addr.09)
            movb    (%in2+y), a
            movb    a, %1
            movb    %1, a
            movb    a, (%incdec.ptr)
            addw    %incdec.ptr, 1, %incdec.ptr
            incw    y
            movw    %incdec.ptr, %out.addr.09

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

Likewise with %incdec.ptr and %out.addr.09:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, %out.addr.09
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            movb    %0, a
            movb    a, (%out.addr.09)
            addw    %out.addr.09, 1, %out.addr.09
            movb    (%in2+y), a
            movb    a, %1
            movb    %1, a
            movb    a, (%out.addr.09)
            addw    %out.addr.09, 1, %out.addr.09
            incw    y

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

X is still free, and %out.addr.09 doesn't do anything X can't:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, x
    for.body:
            movb    (%in1+y), a
            movb    a, %0
            movb    %0, a
            movb    a, (x)
            incw    x
            movb    (%in2+y), a
            movb    a, %1
            movb    %1, a
            movb    a, (x)
            incw    x
            incw    y

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

Remove redundant loads and stores of A:

            cmpw    %size, 0
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            movw    0, y
            movw    %out, x
    for.body:
            movb    (%in1+y), a
            movb    a, (x)
            incw    x
            movb    (%in2+y), a
            movb    a, (x)
            incw    x
            incw    y

            cmpw    y, %size
            bne     for.body
    for.cond.cleanup:

Fix up that CMPW at the beginning to use a register:

            mov     %size, x
            beq     for.cond.cleanup

            ; etc. etc.

And now we finally have 65816 ASM:

            ldx     @size
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            ldy     #0
            ldx     %out
    @for_body:
            sep     #$20
            lda     (@in1),y
            sep     #$20
            sta     $0000,x
            inx
            sep     #$20
            lda     (@in2),y
            sep     #$20
            sta     $0000,x
            inx
            iny

            cpy     @size
            bne     @for_body
    @for_cond_cleanup:

Hoist the first SEP and remove the redundant ones:

            ldx     @size
            beq     for.cond.cleanup

            ; phi nodes for %for.body.preheader
            ldy     #0
            ldx     @out
            sep     #$20
    @for_body:
            lda     (@in1),y
            sta     $0000,x
            inx
            lda     (@in2),y
            sta     $0000,x
            inx
            iny
            cpy     @size
            bne     @for_body
    @for_cond_cleanup:

And now our version is identical to the hand-written version, aside from a trivial difference in how we detect whether to skip the loop.
