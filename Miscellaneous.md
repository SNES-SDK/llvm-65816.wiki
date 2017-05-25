## Linker folding

We may need to fork ld65 to make it fold identical functions that occur in the same bank (or maybe even different banks if the functions are farcall). This would be vital for supporting C++ templates, as well as inline functions that for whatever reason don't get inlined. The same would be useful for merging constant strings and the like, and even vtables (which probably get emitted in every module when all virtual functions are inlined).

We can do this by hashing each object (function or whatever), then comparing the objects whenever the hashes match. If they're identical, they can be folded. Another possible way to do it is to introduce COMDAT sections, as is the usual way this is done for other systems, where COMDAT sections with the same name as a previously processed COMDAT section are discarded whether the contents are identical or not.

## Other

* We need to figure out how we're going to represent NULL pointers and ensure that nothing visible from C ever goes at this address. We could possibly mandate that the linker not put anything at $000000 (at least, not anything used by a C program).
* The C standard specifies that all uninitialized global and static variables (variables with static storage duration) are initialized to zero at program start. That works fine for main RAM (crt0 can simply zero it out), but the assumption that an uninitialized global or static variable is zero does *not* hold for SRAM. We want to make sure the optimizer understands this and does not aggressively replace reads from uninitialized SRAM with zero constants, nor consider reading from uninitialized SRAM undefined behavior. Chances are the compiler already does the Right Thing by default; we just want to make sure.
* We may want chars to be unsigned by default, as is allowed by the standard, simply because they are faster than signed chars.
* Negative array indices are allowed by the C standard. Thus foo[c] where c is a signed char must use sign extension. (WDC's compiler has an option to pretend array indices cannot be negative unless they're constant literals.)
* The C standard guarantees that a null pointer never points to any data. It's no problem to reserve an address such as $000000 for far pointers, but what about near pointers? Do we really want to have to reserve $010000, $020000, etc. as well? While the concept of a "near pointer" is obviously an extension to the language and therefore not covered by the standard, we still don't want to break code that relies on null always being invalid.
