## Compression Modes

SPERR C API supports 3 different compression modes: 1) fixed-bpp, 2) fixed-psnr, and 3) fixed-pwe.

The intended compression mode to use, thus, is passed to the C API by an integer:
```
mode == 1 means fixed-bpp
mode == 2 means fixed-psnr
mode == 3 means fixed-pwe
```
Any other mode numbers passed in will result in error. 

## Compression And Decompression in 2D

A pair of functions provide support for fixed-size compression in 2D:
- `sperr_comp_2d()` takes in a 2D slice and produces a compressed bitstream.
- `sperr_decomp_2d()` decompresses a bitstream and reconstructs a 2D slice.

Each of his pair of functions takes a relatively long list of parameters as documented below. 
Each function would returns 0 upon a successful operation, and a non-zero value upon a failure.

Note that [this page](https://github.com/shaomeng/SPERR/wiki/API:-C-API:-Memory-Management-Of-SPERR-Output)
documents the memory model of SPERR output, and 
this [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/2d.c)
demonstrates the usage of 2D compression and decompression.

### Function Signatures:

```C
int sperr_comp_2d(
    const void* src,  /* Input: buffer that contains a 2D slice */
    int32_t is_float, /* Input: input buffer type: 1 == float, 0 == double */
    size_t dimx,      /* Input: X (fastest-varying) dimension */
    size_t dimy,      /* Input: Y (slowest-varying) dimension */
    int32_t mode,     /* Input: compression mode to use */
    double quality,   /* Input: target quality */
    void** dst,       /* Output: buffer for the output bitstream, allocated by this function */
    size_t* dst_len); /* Output: length of `dst` in byte */
```

```C
int sperr_decomp_2d(
    const void* src,      /* Input: buffer that contains a compressed bitstream */
    size_t src_len,       /* Input: length of the input bitstream in byte */
    int32_t output_float, /* Input: output data type: 1 == float, 0 == double */
    size_t* dimx,         /* Output: X (fast-varying) dimension */
    size_t* dimy,         /* Output: Y (slowest-varying) dimension */
    void** dst);          /* Output: buffer for the output 2D slice, allocated by this function */
```

## Compression And Decompression in 3D

Again, a pair of functions provide support for compression and decompression in 3D:
- `sperr_comp_3d()` compresses a 3D volume and produces a compressed bitstream.
- `sperr_decomp_3d()` decompresses a bitstream and reconstructs a 3D volume.

Each of his pair of functions takes a relatively long list of parameters as documented below. 
Each function would returns 0 upon a successful operation, and a non-zero value upon a failure.


Note that [this page](https://github.com/shaomeng/SPERR/wiki/API:-C-API:-Memory-Management-Of-SPERR-Output)
documents the memory model of SPERR output, and 
this [example code](https://github.com/shaomeng/SPERR/blob/main/examples/C_API/3d.c)
demonstrates the usage of 3D compression and decompression.

### Function Signatures:

```C
int sperr_comp_3d(
    const void* src,  /* Input: buffer that contains a 3D volume */
    int32_t is_float, /* Input: input buffer type: 1 == float, 0 = double */
    size_t dimx,      /* Input: X (fastest-varying) dimension */
    size_t dimy,      /* Input: Y dimension */
    size_t dimz,      /* Input: Z (slowest-varying) dimension */
    size_t chunk_x,   /* Input: preferred chunk dimension in X */
    size_t chunk_y,   /* Input: preferred chunk dimension in Y */
    size_t chunk_z,   /* Input: preferred chunk dimension in Z */
    int32_t mode,     /* Input: compression mode to use */
    double quality,   /* Input: target quality */
    size_t nthreads,  /* Input: number of OMP threads to use. 0 means using all threads. */
    void** dst,       /* Output: buffer for the output bitstream, allocated by this function */
    size_t* dst_len); /* Output: length of `dst` in byte */
```
Note that the volume dimension (`dimx`, `dimy`, `dimz`) is better to be divisible by preferred chunk dimension (`chunk_x`, `chunk_y`, `chunk_z`) but doesn't have to be divisible. 

```C
int sperr_decomp_3d(
    const void* src,      /* Input: buffer that contains a compressed bitstream */
    size_t src_len,       /* Input: length of the input bitstream in byte */
    int32_t output_float, /* Input: output data type: 1 == float, 0 == double */
    size_t nthreads,      /* Input: number of OMP threads to use. 0 means using all threads. */
    size_t* dimx,         /* Output: X (fast-varying) dimension */
    size_t* dimy,         /* Output: Y dimension */
    size_t* dimz,         /* Output: Z (slowest-varying) dimension */
    void** dst);          /* Output: buffer for the output 3D slice, allocated by this function */

```