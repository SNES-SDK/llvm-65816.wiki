## Checking how a backend processes LLVM, pass by pass

Use `-mllvm --printmachineinstrs`:

    clang -O3 -c foo.c -mllvm --print-machineinstrs

This also works with .ll files, not just C and C++ files.
