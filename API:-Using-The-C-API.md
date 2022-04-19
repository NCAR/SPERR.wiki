SPERR is written in C++, so its C++ API should be used when other C++ projects want to integrate SPERR.
However, a C API is easier to integrate with projects in other programming languages, for example, C, Fortran, and Python.
As a result, SPERR provides a C API as well, and it is documented here.

(As of 4/18/2022, the C API has limitations that 1) it's only provided in the fixed-error mode, and 2) it does not support
3D domain decomposition, thus not parallel processing yet.)

## Compilation And Linking
This is a 3-step process:
1. SPERR can be compiled as usual, and it should be configured to produce a dynamic library for C programs to link against.
2. When compiling your project, you should include header `SPERR_C_API.h` which provides a set of C functions.
3. Finally, your project should be dynamically linked against `libSPERR.so` (or `libSPERR.dylib`) to make use of SPERR compression.

This example [Makefile](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/Makefile) demonstrates this usage.


## Fixed-Error Compression In 2D

A pair of functions provide support for fixed-error compression in 2D:
- `sperr_qzcomp_2d()` compresses a buffer and produces a compressed bitstream.
- `sperr_qzdecomp_2d()` decompresses a bitstream and reconstructs a 2D slice.

Each of his pair of functions has many parameters, and the best place to see their specs is the 
[header file](https://github.com/shaomeng/SPERR/blob/main/include/SPERR_C_API.h) itself.
This [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/2d_qz.c)
demonstrates their usage.


## Fixed-Error Compression in 3D

Again, a pair of functions provide support for fixed-error compression in 3D:
- `sperr_qzcomp_3d()` compresses a buffer and produces a compressed bitstream.
- `sperr_qzdecomp_3d()` decompresses a bitstream and reconstructs a 3D volume.

Again, the best place to look at specs of these functions is the 
[header file](https://github.com/shaomeng/SPERR/blob/main/include/SPERR_C_API.h) itself.
This [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/3d_qz.c)
demonstrates their usage.
