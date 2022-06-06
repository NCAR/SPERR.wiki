C++ object `SPERR3D_OMP_D` is used to decompress a bitstream that is produced by `SPERR3D_OMP_C`. Similar to `SPERR3D_OMP_C`, this object decompresses each chunk individually in parallel. Users should include header SPERR3D_OMP_D.h to access this class.

(Note that each chunk is decompressed using a `SPERR3D_Decompressor` instance, so `SPERR3D_Decompressor` is really an intermediate object that should not be used by users.)

## Public Methods

:arrow_right: Specify to use a bitstream that is produced by `SPERR3D_OMP_C`.

:warning: This method parses the bitstream header and sets up internal states of `SPERR3D_OMP_D`. However, it does not
read the actual body of the bitstream.
```C++
auto use_bitstream(const void* ptr, size_t len) -> RTNType;
```
**Input:**
- `ptr`: a raw pointer pointing at the bitstream to decompress.
- `len`: the length of the incoming bitstream.

**Return:**
- Status of this operation.

***

:arrow_right: Specify the number of OpenMP threads to use.
```C++
void set_num_threads(size_t n);
```
**Input:**
- `n`: The number of OpenMP threads to use for compression.

***

:arrow_right: Perform the actual decompression work.
```C++
auto decompress(const void* ptr) -> RTNType;
```
**Input:**
- `ptr`: A raw pointer pointing to the encoded bitstream, which should be the same bitstream passed in to the method `use_bitstream()`.

**Return:**
- Status of this operation.