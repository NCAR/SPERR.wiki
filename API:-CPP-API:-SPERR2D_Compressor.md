When using the C++ API of SPERR, class `SPERR2D_Compressor` performs 2D compression. 
A user should include header `SPERR2D_Compressor.h` to access it.

A CLI program, [`compressor_2d`](https://github.com/shaomeng/SPERR/blob/main/utilities/compressor_2d.cpp), demonstrates usage of this class.

## Public Methods

```C++
template <typename T> auto copy_data(const T* p, size_t len, sperr::dims_type dims) -> RTNType;
```
**Description:** Copy input data from a raw pointer to `SPERR2D_Compressor`'s internal storage.

**Input:**
- `p`: A raw pointer pointing at an array of `float`s or `double`s. It represents the input 2D slice.
- `len`: Number of values in the input array.
- `dims`: Logical 2D dimension of the input array. Note that `dims[2]` must be 1 since the input is a 2D slice.

**Return:** Status of this operation.


***


```C++
auto take_data(std::vector<double>&& buf, sperr::dims_type dims) -> RTNType;
```
**Description:** Take ownership of a buffer that contains 2D slice and put it in `SPERR2D_Compressor`'s internal storage.

**Input:**
- `p`: A rvalue reference of a `double` vector. It represents the input 2D slice.
- `dims`: logical 2D dimension of the input array. Note that `dims[2]` must be 1 since the input is a 2D slice.

**Return:** Status of this operation.

***


```C++
void toggle_conditioning(sperr::Conditioner::settings_type settings);
```
**Description:** Specify pre-conditioning operations to take.

**Input:** 
- `settings`: the [pre-conditioning operations](https://github.com/shaomeng/SPERR/wiki/API:-CPP-API:-Custom-Data-Structures#structures-introduced-by-conditionerh) to perform.

***


```C++
auto compress() -> RTNType;
```
**Description:** Perform the actual compression work.

**Return:** Status of this operation.

***


```C++
auto view_encoded_bitstream() const -> const std::vector<uint8_t>&;
```
**Description:** Provide a reference to the encoded bitstream.

**Return:** A reference to the encoded bitstream.

***


```C++
auto release_encoded_bitstream() -> std::vector<uint8_t>&&;
```
**Description:** Release the ownership of `SPERR2D_Compressor`'s internal storage of the encoded bitstream.

**Return:** A rvalue reference to a vector that contains the encoded bitstream.


***

```C++
auto get_outlier_stats() const -> std::pair<size_t, size_t>;
```
**Description:** In "fixed-PWE" mode, get the number of outliers and the number of bytes cost to encode them.

**Return:** A pair whose first element is the number of outliers and second element is the number of bytes.

***

```C++
auto set_target_bpp(double bpp) -> RTNType;
```
**Description:** Set the compressor to operate in "fixed-size" mode, targeting a specific bit-per-pixel value to achieve.

**Input:**
- `bpp`: target bit-per-pixel value.

**Return:** Status of this operation.

***


```C++
void set_target_qz_level(int32_t q);
```
**Description:** Set the compressor to operate in "fixed-quantization-level" mode, targeting a specific quantization level to achieve.

**Input:**
- `q`: target quantization level.


***

```C++
void set_target_psnr(double psnr);
```
**Description:** Set the compressor to operate in "fixed-psnr" mode, targeting a specific PSNR to achieve.

**Input:**
- `psnr`: target PSNR value. 

***

```C++
void set_target_pwe(double pwe);
```
**Description:** Set the compressor to operate in "fixed-pwe" mode, targeting a specific point-wise error to achieve.

**Input:**
- `pwe`: target maximum point-wise error value. 

***