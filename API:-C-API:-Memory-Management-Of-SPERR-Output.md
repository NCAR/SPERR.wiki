SPERR aims to make its C API simple and making use of only plain C data types.
This page documents the memory management model of SPERR output.

## Compression Output
SPERR's compression output is a compact bitstream, represented as an array of type `uint8_t`.
Thus, the compression output consists of two parts: 1) an `uint8_t` array and 2) the length of this array.

One reality of compression is that the length of this output bitstream is often unknown in advance, 
especially when compressing the input data in the "fixed-error" mode. 
(Sometimes it even can be unknown in the "fixed-size" mode.)
As a result, the C API of SPERR chooses to allocate this output array inside of the function call after it knows
how big of the array to allocate, instead of asking the user to pass in a pre-allocated array.
