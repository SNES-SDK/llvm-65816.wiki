## Subtargets

Memory models are implemented as subtargets. The following are available:
  * Small: near code, near data
  * Medium: far code, near data
  * Compact: near code, far data
  * Large: far code, far data

(These are the same models as used by WDC's compiler, and quite similar to 16-bit x86 memory models.)

## Near vs. far

"Near" code and data reside in the same bank and "far" code and data may or may not reside in a different bank.

We often use terms like "near pointer" and "far pointer", but what we usually really mean is "pointer to near code/data" and "pointer to far code/data". In other words, the nearness or farness is an attribute of the pointee, not the pointer, even though it's the pointer's size that is affected. (This is similar to the confusion caused by the phrases "const pointer" and "volatile pointer".) You can have a near pointer to far data, for example, or even a far pointer to near data (not that the latter often makes sense).

Due to the potential for confusion, though, we should probably start expunging the terms "near pointer" and "far pointer". Instead, perhaps we should use "small pointer" and "big pointer"; it's intuitive enough that a pointer to near is small and a pointer to far is big. This only applies when talking about them outside of code; the programmer would still write, e.g., `far char *foo`, which we describe in words as "a big pointer to char" or "a pointer to a far char", but not a "far pointer to char".

Small pointers can be promoted to big pointers without casting. Big pointers can never be demoted to small pointers without casting. However, casting is only necessary when the referent is near. It is OK to store a far int in a near int without a cast, or to store a `char *far foo` to a `char *near`. This behavior is much like `const` and `volatile`.

Unlike `const` and `volatile`, it makes no sense to declare something as near or far if it is a parameter or non-static local:
  * Wrong: int foo(far int bar);
  * Wrong: int foo(int *far bar);
  * Wrong: int foo(int *near bar);
  * OK: int foo(far int *bar);

We should probably raise an error for the first three, because the programmer is obviously confused if he has written such a thing.

### Mixing pointers

Future versions of the compiler will allow near and far pointers to be used in the same program, at which time the memory models will only specify defaults. Allowing this will probably require extensive modification to clang and LLVM, since LLVM is currently designed to assume that one i8 is like any other. We may have to introduce new data types such as fari8.

A function must always be near or always far. You cannot have a function that is sometimes near and sometimes far, because they require different calling conventions. A variable, however, is free to be considered near in some modules and far in others, which can be useful if the program modifies the DB register. This is tricky to get right and not recommended, but it is possible!

#### An optimization

A module-local function could be compiled as near even if the memory model specifies otherwise. This is possible when:
  * All the calls are from the same section as the function. (Code sections can never cross bank boundaries; the 65816 doesn't support it because PC will wrap around to the beginning of the bank.)
  * The address of the function is never taken.

We could go a step further and demote far pointers to near pointers in similar circumstances, but that might be harder.

A caveat: obviously, a symbol used in inline ASM will have to be the exact type the programmer expects it to be. You can't JSL to a near function.

## The DB register

I (Kef) originally thought the DB register should always be set to match the PB register. But does that make any sense? Code is almost never going to be read as data. So perhaps we should do what wdc816cc does: the compiler doesn't know nor care about the DB register. It's the responsibility of crt0 and the linker script to set it to an appropriate value. The programmer might change it using inline ASM (or perhaps equivalent compiler intrinsics), but this requires some careful and tedious manual management.

This means that stuff such as jump tables and string literals should be stored in the .rodata section and not the .text section. For example, an SNES game might use this scheme for bank 80:
  * 0000-1FFF: .data, .bss, stack
  * 2000-7FFF: hardware regs/reserved
  * 8000-FFA3: .rodata
  * FFA4-FFAF: interrupt handler stubs (they JML to the real handlers, or just RTI or crash)
  * FFB0-FFFF: ROM header and interrupt vector

Thus .data and .rodata share the same bank even though one is in RAM and the other is in ROM. The .text segment would likely be put in bank C1.

## size_t and ptrdiff_t

There is the matter of whether data can cross bank boundaries. If not, then logically no array or structure can be larger than 64 KB, allowing size_t and ptrdiff_t to be 16-bit. If so, then they would have to be 32-bit (but the difference of two near pointers could still be 16-bit). I think the thing to do here might be to provide a command line option.
