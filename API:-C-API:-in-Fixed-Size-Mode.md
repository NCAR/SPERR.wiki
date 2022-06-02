SPERR is written in C++, so its C++ API should be used when other C++ projects want to integrate SPERR.
However, a C API is easier to integrate with projects in other programming languages, for example, C, Fortran, and Python.
As a result, SPERR provides a C API as well, and it is documented here.

## Compilation And Linking
This is a 3-step process:
1. SPERR can be compiled as usual, and it should be configured to:
   1. with option `BUILD_SHARED_LIBS=ON` to produce a dynamic library, and
   2. with option `QZ_TERM=OFF` so it is compiled in fixed-size mode.
2. When compiling your project, you should include header `SPERR_C_API.h` which provides a set of C functions.
3. Finally, your project should be dynamically linked against `libSPERR.so` (or `libSPERR.dylib`) to make use of SPERR compression.

This example [Makefile](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/Makefile) demonstrates this usage.


## Fixed-size Compression And Decompression In 2D

A pair of functions provide support for fixed-size compression in 2D:
- `sperr_sizecomp_2d()` takes in a 2D slice and produces a compressed bitstream.
- `sperr_decomp_2d()` decompresses a bitstream and reconstructs a 2D slice.

Each of his pair of functions takes a relatively long list of parameters as documented below. 
Each function would returns 0 upon a successful operation, and a non-zero value upon a failure.

### Function Signatures
1. `sperr_sizecomp_2d()` for compression:
```C
int sperr_sizecomp_2d(
    const void* src,  /* Input: buffer that contains a 2D slice */
    int32_t is_float, /* Input: input buffer type: 1 == float, 0 == double */
    size_t dimx,      /* Input: X (fastest-varying) dimension */
    size_t dimy,      /* Input: Y (slowest-varying) dimension */
    double bpp,       /* Input: target bit-per-pixel */
    void** dst,       /* Output: buffer for the output bitstream, allocated by this function. The caller needs to free it after using. */
    size_t* dst_len); /* Output: length of `dst` in byte */
```

2. `sperr_decomp_2d()` for decompression:
```C
int sperr_decomp_3d(
    const void* src,      /* Input: buffer that contains a compressed bitstream */
    size_t src_len,       /* Input: length of the input bitstream in byte */
    int32_t output_float, /* Input: output data type: 1 == float, 0 == double */
    int32_t nthreads,     /* Input: number of OMP threads to use */
    size_t* dimx,         /* Output: X (fast-varying) dimension */
    size_t* dimy,         /* Output: Y dimension */
    size_t* dimz,         /* Output: Z (slowest-varying) dimension */
    void** dst);          /* Output: buffer for the output 3D slice, allocated by this function. The caller needs to free it after using. */
```

Note that [this page](https://github.com/shaomeng/SPERR/wiki/API:-C-API:-Memory-Management-Of-SPERR-Output)
documents the memory model of SPERR output.

### Example Code
This [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/2d_size.c)
demonstrates the usage of 2D compression and decompression in fixed-size mode.


## Fixed-Size Compression And Decompression In 3D

Again, a pair of functions provide support for fixed-size compression and decompression in 3D:
- `sperr_sizecomp_3d()` compresses a 3D volume and produces a compressed bitstream.
- `sperr_decomp_3d()` decompresses a bitstream and reconstructs a 3D volume.

Each of his pair of functions takes a relatively long list of parameters as documented below. 
Each function would returns 0 upon a successful operation, and a non-zero value upon a failure.

### Function Signatures

1. `sperr_sizecomp_3d()` for compression:
```C
int sperr_sizecomp_3d(
    const void* src,  /* Input: buffer that contains a 3D volume */
    int32_t is_float, /* Input: input buffer type: 1 == float, 0 == double */
    size_t dimx,      /* Input: X (fastest-varying) dimension */
    size_t dimy,      /* Input: Y dimension */
    size_t dimz,      /* Input: Z (slowest-varying) dimension */
    double bpp,       /* Input: target bit-per-pixel */
    int32_t nthreads, /* Input: number of OMP threads to use */
    void** dst,       /* Output: buffer for the output bitstream, allocated by this function. The caller needs to free it after using. */
    size_t* dst_len); /* Output: length of `dst` in byte */
```

2. `sperr_decomp_3d()` for decompression:
```C
int sperr_decomp_3d(
    const void* src,      /* Input: buffer that contains a compressed bitstream */
    size_t src_len,       /* Input: length of the input bitstream in byte */
    int32_t output_float, /* Input: output data type: 1 == float, 0 == double */
    int32_t nthreads,     /* Input: number of OMP threads to use */
    size_t* dimx,         /* Output: X (fast-varying) dimension */
    size_t* dimy,         /* Output: Y dimension */
    size_t* dimz,         /* Output: Z (slowest-varying) dimension */
    void** dst);          /* Output: buffer for the output 3D slice, allocated by this function. The caller needs to free it after using */
```

Note that [this page](https://github.com/shaomeng/SPERR/wiki/API:-C-API:-Memory-Management-Of-SPERR-Output)
documents the memory model of SPERR output.

### Example Code
This [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/3d_size.c)
demonstrates their usage.

