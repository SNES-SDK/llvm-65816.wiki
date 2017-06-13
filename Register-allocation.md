This is our ideal register allocation scheme. I (Kef) don't really expect LLVM to be able to adhere to this scheme or to find a better one, so we may have to write a custom register allocator.

The rough details of the register allocation scheme are expected to be described in a user guide, albeit with the caveat that the programmer must not rely on them for inline ASM (and in fact using inline ASM will likely invalidate this scheme).

## Strategy

Our register allocation strategy must differ greatly from the traditional one. In the traditional model, things are ideally stuffed into registers and "spilled" onto the stack only when necessary. While that's technically also what we want, on the 65816, we've only got three registers, two of which are useless for any kind of arithmetic beyond incrementing, decrementing, and array indexing. That means that so-called "spilling" should be our default behavior, not a last resort. We should see putting something in a register as an optimization, rather than putting something on the stack as a pessimization.

## Register A

The use of the A register should be pretty obvious:
  * Shuffling values around (though sometimes the index registers may be used instead)
  * Any kind of arithmetic or bitwise operations
  * Function return value

In certain circumstances, it is OK to do 16-bit reads with A even though the values read are 8-bit. For example, this is safe when the values read are from the stack, so long as you're not reading past the bottom of the stack frame. However, I (Kef) am not convinced this optimization is worth the trouble it can cause.

## Registers X and Y

Registers X and Y are always kept 16-bit.

Uses, in roughly descending order of priority:
  * Moving 16-bit values, especially while the M flag is set
  * Quickly incrementing or decrementing a 16-bit value by 2 or 3 (can also be done with A)
  * Short pointers (e.g., `LDA $0000,X` where X is the pointer address)
  * Array indexing
  * Loop counters (often overlaps with array indexing)
  * (X only) The high word of a 32-bit result, or second least significant word of a 64-bit result

Naturally, these uses sometimes conflict with one another. For example, you can't use an index register as a loop counter if both are occupied holding pointers inside the loop body. In that case, the best solution is to use a temporary for the loop counter instead, which is faster than pushing and popping the index register.

Sometimes these conflicts can be resolved by simply generating the code both ways and picking the one that uses fewer CPU cycles.

Register X and register Y have different uses. But Y is more useful, which means X should be used as much as possible for things that don't need Y's extra capabilities.

## Cycle counting

The biggest argument for writing our own register allocator is we know the exact cycle counts of our target hardware. Even though optimization is not complete at the register allocation stage, we still know, for example, that transferring a value from one register to another takes two clock cycles, and transferring a 16-bit value to or from an unaligned direct page takes five cycles.
