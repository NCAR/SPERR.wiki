C++ class `SPERR3D_OMP_C` is responsible for performing 3D compression for *most* users. It takes in a big volume, divides it into many smaller "chunks," and compresses each chunk individually in parallel. Users should include header `SPERR3D_OMP_C.h` to access this class.

(Each chunk is compressed using a `SPERR3D_Compressor` instance, so `SPERR3D_Compressor` is really an intermediate object that should not be used by users directly.)

A CLI program, [`compressor_3d`](https://github.com/shaomeng/SPERR/blob/main/utilities/compressor_3d.cpp), demonstrates usage of this class. 

## Public Methods

```C++
template <typename T> auto copy_data(const T* ptr, size_t len, sperr::dims_type vol_dims, sperr::dims_type chunk_dims) -> RTNType;
```
**Description:** Copy input data from a raw pointer to `SPERR3D_OMP_C`'s internal storage.

**Input:**
- `ptr`: A raw pointer that points to a `float` or `double` array that contains the 3D volume.
- `len`: Number of values in the input array.
- `vol_dims`: Logical dimension of the 3D volume.
- `chunk_dims`: Preferred chunk dimensions. When `vol_dims` isn't multiplies of `chunk_dims`, the program will produce some chunks
that have close but not exact chunk dimensions.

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

**Return:** Status of this operation

***

```C++
auto get_encoded_bitstream() const -> std::vector<uint8_t>;
```
**Description:** Provide a copy of the encoded bitstream to the caller.

**Return:** The encoded bitstream after compression.

***

```C++
void set_num_threads(size_t n);
```
**Description:** Specify the number of OpenMP threads to use.

**Input:**
- `n`: The number of OpenMP threads to use for compression. If `0` is passed in, it will use the maximum number of threads available.

***

```C++
auto get_outlier_stats() const -> std::pair<size_t, size_t>;
```
**Description:** In "fixed-PWE" mode, get the number of outliers and the number of bytes cost to encode them.

**Return:**  A pair whose first element is the number of outliers and second element is the number of bytes.


***


```C++
auto set_bpp(double bpp) -> RTNType;
```
**Description:** Set the compressor to operate in "fixed-size" mode, targeting a specific bit-per-pixel to achieve.

**Input:**
- `bpp`: the target bit-per-pixel value to achieve.

**Return:** Status of this operation

:warning: Note that this function should be called after `copy_data()`, 
i.e., when `SPERR3D_OMP_C` has already known how many values are there in the volume!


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
- `pwe`: target PWE value.

***
