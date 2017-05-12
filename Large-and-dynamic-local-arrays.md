We shouldn't worry about this much for now; we're only noting it for future reference.

Using DP as a frame pointer has the problem that the stack frame cannot be bigger than 256 bytes. Thus, large local arrays are difficult.

Furthermore, the stack frame cannot be expanded while inside a function, meaning VLAs and alloca are difficult regardless of the size of the allocation, unless perhaps we reserve the maximum possible space for any function that uses either.

We could probably get around this by putting them on an extended stack frame, below the memory pointed to by DP. Large local arrays are then treated as though they were defined as pointers that use alloca (i.e., `int foo[1024];` becomes `int *foo = alloca(1024);`).