A COMDAT section is essentially a chunk of duplicate code or data. The linker is expected to discard the duplicates. The essential concept is, if two sections share the same name and are marked COMDAT, then the duplicate can be discarded.

COMDAT sections can (and sometimes basically must) be used for things such as:
  * String literals
  * C++ template instantiations
  * Instantiation of inline functions in cases where the function could not be inlined

ca65 and ld65 do not support COMDAT sections; we will eventually have to add them if we stick with these tools.

## Locality

Some COMDAT sections should be merged only if they occur in the same bank (a "bank-local" section). Others should be merged aggressively, with only one copy in the entire program. Which to use depends on whether the object is intended to be accessed with a near pointer or a far one. For example, a near pointer to a string literal should point to a bank-local section.
