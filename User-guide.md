Stuff that we don't want to forget to eventually tell the programmers who use our compiler!

## Memory models

For now, see [[Memory models]].

Of note is that we strongly recommend that data banks and program banks be kept entirely separate, contrary to the convention sometimes encountered in ASM programming of setting the DB and PB registers to the same bank. It may be slightly less intuitive at first, but you will probably be much happier with it once you're used to it. Of course, if your .data, .bss, .text, and .rodata sections and your stack will all fit into the same bank, then by all means put them there. But it's certainly nice to be able to have up to an entire 64 KB bank devoted entirely to code.

## Safety

### Ensure null pointers never point to valid memory

Because the C and C++ standards mandate that null pointers never point to valid memory, and much code relies on this guarantee, certain memory locations should be reserved. Far data should never be at 0x000000. Near data should never be at 0x0000. Your linker script should ensure that such memory locations are never occupied -- at least, not by anything accessible from C.

If you have a bank with all data and no code, and it's not bank 0, then you don't need to reserve its first byte, because it's impossible to have a near pointer to that bank at all, let alone a null one.

### Use memory barriers when mixing volatile and nonvolatile accesses

(TODO: example of problem code)

We define a macro, `_BARRIER()`, to solve this problem. `_BARRIER()` tells the compiler that any memory accesses before the barrier must be completed by this point.

Memory barriers cost nothing -- no size, no cycles -- beyond the inability of the optimizer to rearrange memory accesses.

### Be wary of undefined behavior

This goes for any compiler on any platform, really, but we just wanted to note that our optimizer does allow some really crazy things to happen if you invoke undefined behavior.

Some typical undefined behaviors to avoid:
  * Signed integer overflow (unless you pass `-fno-strict-overflow`)
  * `foo << 1` where `foo` is a negative signed number
  * Dereferencing a null pointer, even if it's a read and not a write
  * Using the value of an uninitialized local variable
  * Incrementing or decrementing a pointer past the beginning or end of an array (unless it's pointing to the first byte past the end), even if the pointer is never dereferenced afterward

## SNES considerations

This section is only relevant to SNES programming. Those programming the Apple IIGS or embedded systems need not bother with this section.

### LoROM or HiROM?

You may be wondering whether the our devkit is designed to work with LoROM or HiROM. The answer is, it can work quite easily with either, but we feel there is no reason whatsoever to use LoROM unless you want to cannibalize an existing LoROM cartridge to run your game, a practice we do not support. Thus, our crt0 and linker scripts are designed to work with HiROM.

If you want to use LoROM, and it's not because you only have LoROM boards, you are almost certainly making a mistake.

## Optimization

Producing optimal code means knowing your platform(s).

### Prefer unsigned values where possible

Unsigned operations are faster. Some operations such as addition and subtraction are equally fast for signed and unsigned values, but signed comparisons are pretty slow.

### Don't mix 8- and 16-bit values

The 65816 has an 8-bit bus and so 8-bit code tends to be faster. 16-bit code still performs OK, though, and it's often more convenient. What can kill your performance (and bloat your code a bit) is constantly switching between 8- and 16-bit code. The performance is probably irrelevant most of the time, but you don't want to be doing it in a tight loop, for example.

For one thing, the compiler must emit a `SEP` or `REP` instruction every time you switch between 8-bit and 16-bit operations. The compiler may sometimes reorder your operations to minimize the number of times this has to be done, but you shouldn't rely on it.

For another, promoting an 8-bit value to 16-bit is a bit slow. If it's unsigned, the compiler has to zero out the high byte (`AND #$00FF`). If it's signed, it's even worse: the compiler has to extend the sign, which takes several instructions.

One exception to this is you may want to make loop counters 16-bit for simple loops. This is because the compiler will try to use an index register for your loop counter, and those are kept in 16-bit mode. Note that the compiler will not use an index register for your loop counter if your loop makes a non-inline function call. If performance is really important in that function, you'll want to examine the ASM output to see what the compiler does.

### Bit shifts are slow (but not always)

If you've programmed 6502 or 65816 ASM, you probably know that the processor can only shift one bit at a time. Shifting a 64-bit value by 3 takes a long time, especially if it's not an in-place shift!

(This next section or two probably won't apply to early versions of the compiler:)

That said, the compiler is pretty smart and will optimize certain shifting patterns. For example, `foo << 8` (where `foo` is 16-bit) can be done in two instructions: `XBA` followed by `AND #$00FF`. For `(foo << 8) | (foo >> 8)` we can do one better: just `XBA`. `foo >> 15` becomes something like `ASL; ROL; AND #$0001`.

Shifting by a variable amount is definitely slow, but it might be faster than any of the alternatives. The compiler has two options here: either generate a loop (slow but compact) or generate a jump or call table (large but usually faster).

When in doubt, examine the compiler's ASM output.

### Ye olde shift trick

One of the oldest tricks in the book is using shifts in place of multiplication and division. Well, you don't need to do it, because the compiler is smart enough to do it for you. So be unafraid to write things such as `foo*2`; the compiler will do the right thing and your code will often be clearer and easier to read.

There are times where shifts are *not* equivalent. A frequent mistake is to do something like `foo << 1` where `foo` is negative; according to the C standard, the operation is undefined! Multiplying by two instead will still use a shift instruction under the hood, and it will never be considered undefined behavior so long as the result doesn't overflow.

However...

Doing `foo >> 1` where `foo` is a negative number is problematic. This will round away from zero, whereas `foo/2` will round toward zero. The compiler doesn't know whether you care which way it rounds and will always use a division operation for signed division. In the rare case where you want to divide a potentially negative number by 2 and don't care which way it rounds, you may prefer an explicit shift.

If you must multiply or divide a signed number but you know it can never be negative, cast it to unsigned.

### Registers

The compiler is pretty smart about taking advantage of the index registers. In fact, it's so smart about it that the `register` keyword is, for all intents and purposes, completely ignored. This isn't really our own decision; it's part of the design of clang and LLVM. Nonetheless, even if it were up to us, we'd probably ignore it anyway, simply because the compiler is much more likely to be right about what should be in a register and what shouldn't.

Nonetheless, it may be helpful to think about how the compiler is likely to allocate its registers. Near pointers are often stored in registers. Array indexing always uses an index register, unless the index can be computed at compile time (which requires, among other things, that the index be a constant or an expression that resolves to a constant). The compiler will prefer to use registers for loop counters, but not if both index registers are needed for something else in the body of the loop. The index registers are also often used to do simple operations with 16-bit data while the accumulator is in 8-bit mode, but this behavior is hard to predict and certainly shouldn't be relied on.

As always, when in doubt, consult the compiler's assembly output.

## Expansion chips

There are no particular plans at the moment to support any of the SNES's expansion coprocessors, except the SA-1 is supported by default since it's just a faster 65816. Future versions of the compiler might be able to take advantage of the SA-1's multiplication and division registers, but inline functions to use them can already be written.

No special compiler support is needed to support the DSP1, since its functions can be accessed via registers. However, future versions of the compiler might be able to take advantage of its math functions.

Before we consider support for the Super FX, we would first like there to be a way to make new Super FX chips. We do not want to see existing Super FX games cannibalized to produce new Super FX cartridges.
