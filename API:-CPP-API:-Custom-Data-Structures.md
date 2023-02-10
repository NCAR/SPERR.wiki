SPERR uses a few custom data Structures to simplify the codebase. This page explains each of them. 

## Structures Introduced By `sperr_helper.h`

1. `sperr::vecd_type`
   - Definition: `std::vector<double>`
   - Purpose: acts as a buffer for either data or wavelet coefficients.

2. `sperr::vec8_type`
   - Definition: `std::vector<uint8_t>`
   - Purpose: acts as a buffer for compact bitstreams.

3. `sperr::dims_type`
   - Definition: `std::array<size_t, 3>`
   - Purpose: stores the logical dimension of a 2D slice or 3D volume. When storing 2D slices, the third element of a `dims_type` must be 1.

4. `sperr::RTNType`
   - Definition: `enum class RTNType{}`
   - Purpose: stores a collection of possible return values with meaningful names.