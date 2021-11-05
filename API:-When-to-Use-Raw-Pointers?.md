SPERR strongly discourages the use of raw pointers in its code base for safety, 
performance, and other reasons. 
Instead, programmers should consider using smart pointers (mostly
`std::unique_ptr<>`) and containers (e.g., `std::vector<>`).
However, there are a few exceptional cases where raw pointers make a lot more
sense and they can be used. 
Overall, the use of raw pointers still needs to be looked
at on a case-by-case basis

## When to Use Raw Pointers?
1. When SPERR interacts with other projects and they might give SPERR a raw pointer.
  - Example: when SPERR takes in input from NetCDF libraries, and NetCDF provides a raw pointer.
  - Example: when SPERR calls ZSTD compression routines.
2. When SPERR *has* to use C libraries that use raw pointers.
  - Example: when SPERR calls `fread()` and `fwrite()` from `cstdio`. 
    (This isn't really a good example because we should look into using `fstream`s provided by C++.
3. When doing type punning stuff.
  - Example: when SPERR puts 8 bytes representing a `double` to an arbitrary position in an output stream.
  - Example: when SPERR reads in a file from disk as `uint8_t`s, and treats the stream as `double` or `float` values.
4. When SPERR borrows code from other open-source projects and it's hard to 
   convert it away from raw pointers.
  - Example: SPERR uses wavelet transform code from QccPack, which is written using raw pointers,
    and it's a little tricky (but not impossible), to convert.

## Q&A
1. Q: If I want to specify a function to process a specific range of a long array, 
   what are my options?
  - A: Pass in the begin and end iterators of the range. This is the convention of modern C++.


