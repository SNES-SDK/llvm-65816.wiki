Function pointers are 32-bit and must point a function declared with the farcall calling convention. The least significant byte of a function pointer is always 0x5C, which is a `JML foo` opcode. The other three bytes are the address in little-endian format.

This makes every function pointer into a farcall function. If the function pointer is global or static, it can be called directly just like a function. For example, assuming there's a global `void (*some_global_fp)()`:

    some_global_fp = some_func;
    some_global_fp();

This becomes:

    ; assume accumulator is in 16-bit mode

    ; some_global_fp = some_func;
    lda #(<some_func << 8) | $5c            ; $5C = JML foo
    sta some_global_fp
    lda #(^some_func << 8) | >some_func
    sta some_global_fp+2

    ; some_global_fp is now (some_func << 8) | $5C

    ; some_global_fp();
    jsl some_global_fp

We say that the function pointer is a trampoline, because execution bounces into it (the JSL) and right back out of it (the JML inside the pointer).

If the function pointer is a local variable or parameter, or if it's accessed through a pointer, we have to do a little bit more work, because you can't directly JSL to an address on the direct page, on the stack, or in an array. We solve this problem by simply having a global function pointer called `_$trampoline` to use as scratch space. To call the local function pointer, we move it into `_$trampoline` and call it the same way as above.

**NB:** It's at least theoretically possible for an interrupt to trigger in between setting `_$trampoline` and calling the function. It's about the chance of getting struck by lightning for most programs, but imagine a program that calls a pointer to a small function a zillion times in a loop. Because of this, we'd need to save `_$trampoline` on the stack in the prologue of any ISR that might use it (including any ISR that calls an external function).

## A safer way to call a local function pointer

This avoids race conditions and avoids the need for a global trampoline variable, but it's just a little bit bigger and slower. We'll assume the pointer is in the same format as a global function pointer:

            ; We assume the index registers are in 16-bit mode
            ; Put our return address on the stack
            phk
            pea     @lbl - 1

            ; Put the address of the function we're calling on the stack
            sep     #$20                        ; 8-bit accumulator
            lda     funcptr + 3                 ; bank byte
            pha
            ldx     funcptr + 1                 ; get the rest of the address
            dex                                 ; return addresses must be off by one
            phx

            ; Jump to the address we just pushed on the stack
            rtl
    @lbl:

We can save two bytes and a few cycles if we require local function pointers to have their low 16 bits predecremented. Then the LDX, DEX, PHX dance becomes a simple PEI. This would mean we decrement the address when assigning from a global function pointer to a local one and increment it when doing vice versa; the thinking here is function pointers are called more often than they're assigned, so calling needs to be the more efficient operation.

## Pointers in structs and classes

Function pointers in structs can be either global or local, depending on whether the struct itself is global or local and whether it is accessed through a pointer (in which case the local method of calling it must be used).

Vtables are always accessed through a pointer. For example, the second line of this:

    MyClass &my_object = getMyObject();
    my_object.foo(42);

essentially becomes something like this:

    my_object->vtable[3](my_object, 42);

(If we know for sure that my_object is an instance of MyClass and not a subclass, we skip the vtable and call MyClass::foo directly.)

Because of this, we might store function pointers in a vtable in a format that's more useful than the global pointer format.