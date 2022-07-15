C++ object `SPERR3D_OMP_D` is used to decompress a bitstream that is produced by `SPERR3D_OMP_C`. Similar to `SPERR3D_OMP_C`, this object decompresses each chunk individually in parallel. Users should include header SPERR3D_OMP_D.h to access this class.

(Note that each chunk is decompressed using a `SPERR3D_Decompressor` instance, so `SPERR3D_Decompressor` is really an intermediate object that should not be used by users.)

A CLI program, [`decompressor_3d`](https://github.com/shaomeng/SPERR/blob/main/utilities/decompressor_3d.cpp),  demonstrates usage of this class.

## Public Methods


```C++
auto use_bitstream(const void* ptr, size_t len) -> RTNType;
```
**Description:** Specify to use a bitstream that is produced by `SPERR3D_OMP_C` as input.

**Input:**
- `ptr`: a raw pointer pointing at the bitstream to decompress.
- `len`: the length of the incoming bitstream in bytes..

**Return:** Status of this operation.

**Note:** This method parses the bitstream header and sets up internal states of `SPERR3D_OMP_D`. However, it does not
read the actual body of the bitstream.

***

```C++
void set_num_threads(size_t n);
```
**Description:** Specify the number of OpenMP threads to use.

**Input:**
- `n`: The number of OpenMP threads to use for compression. If `0` is passed in, it will use the maximum number of threads.

***

```C++
auto decompress(const void* ptr) -> RTNType;
```
**Description:** Perform the actual decompression work.

**Input:**
- `ptr`: A raw pointer pointing to the encoded bitstream, which should be the same bitstream passed in to the method `use_bitstream()`.

**Return:** Status of this operation.

***

 
```C++
auto get_dims() const -> sperr::dims_type;
```
**Description:** Provide dimension information of the decompressed data volume. 

**Return:** Dimensions of the decompressed volume.

**Note:** This information can be known after the `use_bitstream()` function call, i.e., there is no need to perform `decompress()` to retrieve the dimension information.

***


```C++
auto release_data() -> std::vector<double>&&;
```
**Description:** Release the ownership of the decompressed data volume which is held internally by `SPERR3D_OMP_D`.

**Return:** A rvalue reference (which represents ownership) of the decompressed volume.

***


```C++
auto view_data() const -> const std::vector<double>&;
```
**Description:** Provide a reference to the decompressed data volume which is held internally by `SPERR3D_OMP_D`.

**Return:** A const reference to the internal decompressed data volume.

***


```C++
template <typename T> auto get_data() const -> std::vector<T>;
```
**Description:** Provide a copy of the decompressed data in `float` or `double` format.

**Return:** An array that contains the decompressed data volume.

***