SPERR is written in C++, so its C++ API should be used when other C++ projects want to integrate SPERR.
However, a C API is easier to integrate with code written in other programming languages, for example, C, Fortran, and Python.
As a result, SPERR provides a C API as well, and it is documented here.

(As of 4/18/2022, the C API has limitations that 1) it's only provided in the fixed-error mode, and 2) it does not support
3D domain decomposition, thus not parallel processing yet.)

## Compilation And Linking
This is a 3-step process:
1. SPERR can be compiled as usual, and it should be configured to produce a dynamic library for C programs to link against.
2. When compiling your project, you should include header `SPERR_C_API.h` which provides a set of C functions.
3. Finally, your project should be dynamically linked against `libSPERR.so` (or `libSPERR.dylib`) to make use of SPERR compression.

In the source tree, an example Makefile (`examples/C_API/Makefile`) demonstrates thhis usage.


## Fixed-Error Compression In 2D

A pair of functions provide support for fixed-error compression in 2D:
- `sperr_qzcomp_2d()` compresses a buffer and produces a compressed bitstream.
- `sperr_qzdecomp_2d()` decompresses a bitstream and reconstructs a 2D slice.

Each of his pair of functions has many parameters, and the best place to see their specs is the header file itself.

