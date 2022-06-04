Class `SPERR2D_Decompressor` performs 2D decompression. A user should include header `SPERR2D_Decompressor.h` to access this class.

## Public Methods
➡️ Use a bitstream that is provided by a raw pointer. The content of this bitstream will be copied to the 
internal storage of `SPERR2D_Decompressor`.
```C++
auto use_bitstream(const void* p, size_t len) -> RTNType;
```
**Input:**
- `p`: A raw pointer pointing to a memory block containing a bitstream.
- `len`: Length of the memory block in bytes.
**Return:**
- Status of this operation.

➡️ Perform the actual decompression work.
```C++
auto decompress() -> RTNType;
```
**Return:**
- Status of this operation