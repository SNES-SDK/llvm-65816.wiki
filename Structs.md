Small unpacked structs should be padded to the nearest power of two. This way it's faster to index into arrays of them.

For large structs -- bigger than 8 or maybe 16 bytes -- we could maybe pad by sums of two powers of two instead. For example, a 17-byte struct could be padded to 24 bytes instead of 32. For example:

    struct struct24
    {
        // 24 bytes of data here
    } my_array[size];

The offset of my_array[i] is `i*24`, which is `i*16 + i*8`, which is `(i << 4) + (i << 3)`. This does require a whopping 7 shifts, so padding to 32 would make much faster and smaller code (5 shifts and no add), but it's still better than a full multiply.
