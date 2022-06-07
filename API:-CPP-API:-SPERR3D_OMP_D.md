C++ object `SPERR3D_OMP_D` is used to decompress a bitstream that is produced by `SPERR3D_OMP_C`. Similar to `SPERR3D_OMP_C`, this object decompresses each chunk individually in parallel. Users should include header SPERR3D_OMP_D.h to access this class.

(Note that each chunk is decompressed using a `SPERR3D_Decompressor` instance, so `SPERR3D_Decompressor` is really an intermediate object that should not be used by users.)

A CLI program, [`decompressor_3d`](https://github.com/shaomeng/SPERR/blob/main/utilities/decompressor_3d.cpp),  demonstrates usage of this class.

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

***

:arrow_right: Provide dimension information of the data volume. 

:warning: This information can be known after the `use_bitstream()` function call, i.e., there is no need to perform `decompress()` to retrieve the dimension information.
```C++
auto get_dims() const -> sperr::dims_type;
```
**Return:**
- Dimensions of the volume to be decompressed.

***

:arrow_right: Release the ownership of the decompressed data volume which is held internally by `SPERR3D_OMP_D`.
```C++
auto release_data() -> std::vector<double>&&;
```
**Return:**
- A rvalue reference (which represents ownership) of the decompressed volume.

***

:arrow_right: Provide a reference to the decompressed data volume which is held internally by `SPERR3D_OMP_D`.
```C++
auto view_data() const -> const std::vector<double>&;
```
**Return:**
- A const reference to the internal decompressed data volume.

***

:arrow_right: Provide a copy of the decompressed data in `float` or `double` format.
```C++
template <typename T> auto get_data() const -> std::vector<T>;
```
**Return:**
- An array that contains the decompressed data volume.

## Fixed-Size Mode Specific Methods

:arrow_right: Specify a bit-per-pixel to decompress using only a portion of the bitstream.
For example, if the bitstream was produced using a bit-per-pixel value of 8.0 BPP, then you can
specify to decode using only half of the encoded bits, i.e., 4.0 BPP. This usage is pretty rare though.
```C++
auto set_bpp(double bpp) -> RTNType;
```
**Input:**
- `bpp`: the target bit-per-pixel value to use for a partial decompression.

**Return:**
- Status of this operation.