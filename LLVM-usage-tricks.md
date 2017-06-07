## -mllvm command line option reference

Use `clang -c foo.c -mllvm -help-hidden`. If you have `llc` or `opt` installed, you can pass `-help-hidden` to them instead.

## Checking the output of LLVM passes

Use `-mllvm -print-after-all`:

    clang -O3 -c foo.c -mllvm -print-after-all

This also works with .ll files, not just C and C++ files.

For checking only the backend, use `-print-machineinstrs` instead of `-print-after-all`.
