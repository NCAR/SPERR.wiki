When using the C++ API of SPERR, class `SPERR2D_Compressor` performs 2D compression. 
A user should include header `SPERR2D_Compressor.h` to access it.

## Public Methods
1. Copy input data from a raw pointer:
```C++
template <typename T> auto copy_data(const T* p, size_t len, sperr::dims_type dims) -> RTNType;
```