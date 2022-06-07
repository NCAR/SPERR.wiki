C++ class `SPERR3D_OMP_C` is responsible for performing 3D compression for *most* users. It takes in a big volume, divides it into many smaller "chunks," and compresses each chunk individually in parallel. Users should include header `SPERR3D_OMP_C.h` to access this class.

(Each chunk is compressed using a `SPERR3D_Compressor` instance, so `SPERR3D_Compressor` is really an intermediate object that should not be used by users directly.)

A CLI program, [`compressor_3d`](https://github.com/shaomeng/SPERR/blob/main/utilities/compressor_3d.cpp), demonstrates usage of this class. 

## Public Methods
:arrow_right: Copy input data from a raw pointer to `SPERR3D_OMP_C`'s internal storage.
```C++
template <typename T> auto copy_data(const T* ptr, size_t len, sperr::dims_type vol_dims, sperr::dims_type chunk_dims) -> RTNType;
```
**Input:**
- `ptr`: A raw pointer that points to a `float` or `double` array that contains the 3D volume.
- `len`: Number of values in the input array.
- `vol_dims`: Logical dimension of the 3D volume.
- `chunk_dims`: Preferred chunk dimensions. When `vol_dims` isn't multiplies of `chunk_dims`, the program will produce some chunks
that have close but not exact chunk dimensions.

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
- Status of this operation

***

:arrow_right: Provide a copy of the encoded bitstream to the caller.
```C++
auto get_encoded_bitstream() const -> std::vector<uint8_t>;
```
**Return:**
- The encoded bitstream after compression.

***

:arrow_right: Specify the number of OpenMP threads to use
```C++
void set_num_threads(size_t n);
```
**Input:**
- `n`: The number of OpenMP threads to use for compression.

## Fixed-Size Mode Specific Methods

:arrow_right: Set the target bit-per-pixel value to achieve. 

:warning: Note that this function should be called after `copy_data()`, 
i.e., when `SPERR3D_OMP_C` has already known how many values are there in the volume!
```C++
auto set_bpp(double bpp) -> RTNType;
```
**Input:**
- `bpp`: the target bit-per-pixel value to achieve.

**Return:**
- Status of this operation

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

:arrow_right: Provide statistics (number and bytes) on outlier correction.
```C++
auto get_outlier_stats() const -> std::pair<size_t, size_t>;
```
**Return:**
- A pair structure. Say the pair is named `p`, then `p.first` has the number of outliers corrected, and `p.second` has the total number of bytes to correct them. 