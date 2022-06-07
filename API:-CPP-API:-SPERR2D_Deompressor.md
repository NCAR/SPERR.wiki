Class `SPERR2D_Decompressor` performs 2D decompression. A user should include header `SPERR2D_Decompressor.h` to access this class.

A CLI program, [`decompressor_2d`](https://github.com/shaomeng/SPERR/blob/main/utilities/decompressor_2d.cpp), demonstrates usage of this class.

## Public Methods
:arrow_right: Use a bitstream that is provided by a raw pointer. The content of this bitstream will be copied to the 
internal storage of `SPERR2D_Decompressor`.
```C++
auto use_bitstream(const void* p, size_t len) -> RTNType;
```
**Input:**
- `p`: A raw pointer pointing to a memory block containing a bitstream.
- `len`: Length of the memory block in bytes.
**Return:**
- Status of this operation.

***

:arrow_right: Perform the actual decompression work.
```C++
auto decompress() -> RTNType;
```
**Return:**
- Status of this operation.

***

:arrow_right: Get the dimension of decompressed 2D slice.
```C++
auto get_dims() const -> sperr::dims_type;
```
**Return:**
- The dimension of decompressed 2D slice with the third dimension being 1.

***

:arrow_right: View the reconstructed 2D slice without making a copy.
```C++
auto view_data() const -> const std::vector<double>&;
```
**Return:**
- A reference to the 2D slice internally stored in `SPERR2D_Decompressor`.

***

:arrow_right: Release the ownership of the 2D slice internally held by `SPERR2D_Decompressor`.
```C++
auto release_data() -> std::vector<double>&&;
```
**Return:**
- An rvalue reference to the 2D slice.

***

:arrow_right: Make a copy of the reconstructed 2D slice in `float` or `double` precision and return it.
```C++
template <typename T> auto get_data() const -> std::vector<T>;
```
**Return:**
- An array that contains the reconstructed 2D slice.

## Fixed-Size Specific Methods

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