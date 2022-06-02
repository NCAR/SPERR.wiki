## Header Parser
This function parses the header (the first dozen or so) bytes of a SPERR bitstream and reports information contained in it.
The specific types of information reported are listed in the function signature section.

### Function Signature
```C
void sperr_parse_header(
    const void* ptr,        /* Input: the bitstream to parse */
    int32_t* version_major, /* Output: major version number */
    int32_t* zstd_applied,  /* Output: if ZSTD applied (0 == no ZSTD; 1 == ZSTD applied) */
    int32_t* is_qz_term,    /* Output: compression mode (0 == fixed-size; 1 == fixed-error) */
    int32_t* is_3d,         /* Output: 3D volume or 2D slice (0 == 2D, 1 == 3D) */
    uint32_t* dim_x,        /* Output: X dimension */
    uint32_t* dim_y,        /* Output: Y dimension */
    uint32_t* dim_z);       /* Output: Z dimension (undefined value for 2D slices) */
```