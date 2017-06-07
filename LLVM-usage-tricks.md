## -mllvm command line option reference

Want to know what options -mllvm takes? If you have `llc` or `opt` installed, just do `llc -help-hidden` or `opt -help-hidden`. If not, you have to use clang as a workaround:

    clang -c foo.c -mllvm -help-hidden

(clang will complain if you don't specify a file to compile, even though you're not interested in compiling anything.)

## Checking the output of LLVM passes

Use `-mllvm -print-after-all`:

    clang -O3 -c foo.c -mllvm -print-after-all

This also works with .ll files, not just C and C++ files.

For checking only the backend, use `-print-machineinstrs` instead of `-print-after-all`.
