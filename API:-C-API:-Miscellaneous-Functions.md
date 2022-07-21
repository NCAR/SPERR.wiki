## Header Parser
This function parses the header (the first dozen or so) bytes of a SPERR bitstream and reports information contained in it.
The specific types of information reported are listed in the function signature section.

```C
void sperr_parse_header(
    const void* ptr,        /* Input: the bitstream to parse */
    int32_t* version_major, /* Output: major version number */
    int32_t* zstd_applied,  /* Output: if ZSTD applied (0 == no ZSTD; 1 == ZSTD applied) */
    int32_t* is_3d,         /* Output: 3D volume or 2D slice (0 == 2D, 1 == 3D) */
    int32_t* orig_is_float, /* Output: Precision of the original input (0 == double, 1 == float) */
    uint32_t* dim_x,        /* Output: X dimension */
    uint32_t* dim_y,        /* Output: Y dimension */
    uint32_t* dim_z);       /* Output: Z dimension (undefined value for 2D slices) */
```

## Decompression With a User-Provided Memory Space
In case the dimension of the decompressed slice or volume is already known, one can pre-allocate an appropriate memory buffer and pass it to
SPERR for decompression. In this case, SPERR will not perform any memory management task.

```C
int sperr_decomp_user_mem(
    const void* src,      /* Input: buffer that contains a compressed bitstream */
    size_t src_len,       /* Input: length of the input bitstream in byte */
    int32_t output_float, /* Input: output data type: 1 == float, 0 == double */
    size_t nthreads,      /* Input: number of OMP threads to use. 0 means using all threads. */
    void* dst);           /* Output: decompressed slice or volume in memory allocated by caller */
```