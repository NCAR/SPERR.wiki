When using the C++ API of SPERR, class `SPERR2D_Compressor` performs 2D compression. 
A user should include header `SPERR2D_Compressor.h` to access it.

A utility program, [`compressor_2d`](https://github.com/shaomeng/SPERR/blob/main/utilities/compressor_2d.cpp), demonstrates usage of this class.

## Public Methods
:arrow_right: Copy input data from a raw pointer to `SPERR2D_Compressor`'s internal storage.
```C++
template <typename T> auto copy_data(const T* p, size_t len, sperr::dims_type dims) -> RTNType;
```
**Input:**
- `p`: A raw pointer pointing at an array of `float`s or `double`s. It represents the input 2D slice.
- `len`: Number of values in the input array.
- `dims`: Logical 2D dimension of the input array. Note that `dims[2]` must be 1 since the input is a 2D slice.

**Return:**
- Status of this operation.


***

:arrow_right: Take ownership of a buffer that contains 2D slice and put it in `SPERR2D_Compressor`'s internal storage.
```C++
auto take_data(std::vector<double>&& buf, sperr::dims_type dims) -> RTNType;
```
**Input:**
- `p`: A rvalue reference of a `double` vector. It represents the input 2D slice.
- `dims`: logical 2D dimension of the input array. Note that `dims[2]` must be 1 since the input is a 2D slice.

**Return:**
- Status of this operation.

***

:arrow_right: Specify pre-conditioning operations to take.
```C++
void toggle_conditioning(sperr::Conditioner::settings_type settings);
```

**Input:**
- `settings`: the [pre-conditioning operations](https://github.com/shaomeng/SPERR/wiki/API:-CPP-API:-Custom-Data-Structures#structures-introduced-by-conditionerh) to perform.

***

:arrow_right: Perform the actual compression work.
```C++
auto compress() -> RTNType;
```
**Return:**
- Status of this operation.

***

:arrow_right: Provide a reference to the encoded bitstream.
```C++
auto view_encoded_bitstream() const -> const std::vector<uint8_t>&;
```
**Return:**
- A reference to the encoded bitstream.

***

:arrow_right: Release the ownership of `SPERR2D_Compressor`'s internal storage of the encoded bitstream.
```C++
auto release_encoded_bitstream() -> std::vector<uint8_t>&&;
```
**Return:**
- A rvalue reference to a vector that contains the encoded bitstream.

## Fixed-Size Mode Specific Methods

:arrow_right: Set the target bit-per-pixel value to achieve.
```C++
auto set_bpp(double bpp) -> RTNType;
```
**Input:**
- `bpp`: target bit-per-pixel value.

**Return:**
- Status of this operation.

## Fixed-Error Mode Specific Methods
:arrow_right: Set a target quantization level.
```C++
void set_qz_level(int32_t q);
```
**Input:**
- `q`: target quantization level

***

:arrow_right: Set a maximum point-wise error to honor
```C++
void set_tolerance(double tol);
```
**Input:**
- `tol`: The maximum point-wise error value to honor. If `tol` is zero or a negative value, 
then the compressor will not attempt to perform any outlier correction.