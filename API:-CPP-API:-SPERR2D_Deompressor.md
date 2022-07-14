Class `SPERR2D_Decompressor` performs 2D decompression. A user should include header `SPERR2D_Decompressor.h` to access this class.

A CLI program, [`decompressor_2d`](https://github.com/shaomeng/SPERR/blob/main/utilities/decompressor_2d.cpp), demonstrates usage of this class.

## Public Methods

```C++
auto use_bitstream(const void* p, size_t len) -> RTNType;
```
**Description:**  Use a bitstream that is provided by a raw pointer. The content of this bitstream will be copied to the 
internal storage of `SPERR2D_Decompressor`.

**Input:**
- `p`: A raw pointer pointing to a memory block containing a bitstream.
- `len`: Length of the memory block in bytes.

**Return:** Status of this operation.

***


```C++
auto decompress() -> RTNType;
```
**Description:** Perform the actual decompression work.

**Return:** Status of this operation.

***

```C++
auto get_dims() const -> sperr::dims_type;
```
**Description:** Get the dimension of decompressed 2D slice.

**Return:** The dimension of decompressed 2D slice with the third dimension being 1.

***


```C++
auto view_data() const -> const std::vector<double>&;
```
**Description:** View the reconstructed 2D slice without making a copy.

**Return:** A reference to the 2D slice internally stored in `SPERR2D_Decompressor`.

***


```C++
auto release_data() -> std::vector<double>&&;
```
**Description:** Release the ownership of the 2D slice internally held by `SPERR2D_Decompressor`.

**Return:** An rvalue reference to the 2D slice.

***


```C++
template <typename T> auto get_data() const -> std::vector<T>;
```
**Description:** Make a copy of the reconstructed 2D slice in `float` or `double` precision and return it.

**Return:**  An array that contains the reconstructed 2D slice.

***
