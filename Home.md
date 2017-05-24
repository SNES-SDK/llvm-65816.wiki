## Preliminary stuff
Anything in this section is subject to change at any time. If you have an idea, just throw it on here.

* [[Calling convention]]
* [[Function pointers]]
* [[Structs]]
* [[Volatiles]]
* [[Large and dynamic local arrays]]
* [[Floating point]]
* [[Optimizations]]
* [[Miscellaneous]]

## Examples
* [[Hello, world!]]

## Some useful links

Other 65816 compilers:
* [WDCTools](http://wdc65xx.com/WDCTools) (**BACK UP YOUR SYSTEM PATH VARIABLE BEFORE INSTALLING**)
* [TCC-65816](https://github.com/conleon/snes-sdk)
* [LCC-65816](http://www.6502.org/tools/lang/)

65816 documentation:
* [WDC documentation](http://westerndesigncenter.com/wdc/documentation/w65c816s.pdf)
* [WDC documentation errata](http://6502org.wikidot.com/errata-datasheets-w65c816s) (for an older version than the above)
* [WDC816 compiler documentation](http://www.westerndesigncenter.com/wdc/documentation/816cc.pdf) (useful for comparison)

LLVM documentation:
* ["Building an LLVM Backend" presentation slides](http://llvm.org/devmtg/2014-04/PDFs/Talks/Building%20an%20LLVM%20backend.pdf)
* [Life of an Instruction in LLVM](http://eli.thegreenplace.net/2012/11/24/life-of-an-instruction-in-llvm)

Candidate libc implementations:
* [newlib](http://www.sourceware.org/newlib/)

Miscellaneous:
* [godbolt](https://godbolt.org/) can be a quick way to check the LLVM IR output of C and Rust code. (Choose a clang compiler and pass in the `-emit-llvm` flag.) It'll be for the wrong architecture, but probably still pretty close.
