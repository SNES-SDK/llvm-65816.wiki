## Choice of object format
Our main options appear to be:
  * ELF
  * COFF
  * cc65
  * WDC

cc65's object format is undocumented, but it can be ascertained by reading the source code.

WDC's object format is undocumented as far as I know, and there is no source code, so this idea appears to be a non-starter unless some documentation comes along.


## ELF/COFF relocation table

This is the table used to resolve external symbols, and it's similar in both ELF and COFF formats.

These are the types of relocations we could conceivably need:
  * Insert bank of symbol (1 byte)
  * Insert low word of symbol address (2 bytes)
  * Insert full symbol address (3 bytes) -- equivalent to inserting low address followed by byte
  * Insert low word of symbol address minus one (2 bytes)
  * Insert relative branch (2 bytes) -- only for position-independent code
