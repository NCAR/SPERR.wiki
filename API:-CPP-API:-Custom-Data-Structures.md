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

## Structures Introduced By `Conditioner.h`

1. `sperr::Conditioner::settings_type`
   - Definition: `std::array<bool, 4>`
   - Purpose: stores conditioning operations to apply or have already applied.
     - `settings[0]` toggles the on/off of operation "subtract mean." **Default:** ON
     - `settings[1]` toggles the on/off of operation "divide by rms." **Default:** OFF
     - `settings[2]` and `settings[3]` are not used right now.
   - Note: Most users won't need to change the default values. 