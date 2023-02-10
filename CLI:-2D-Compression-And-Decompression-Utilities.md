## 2D Compression

CLI utility `compressor_2d` takes in a raw 2D slice in single- or double-precision floating point format, 
performs SPERR compression, and outputs the compact bitstream.
It can also output the compressed and then decompressed slice for evaluation purposes. 
Finally, it can calculate statistics (PSNR, L-Infty, and [Accuracy Gain](https://dl.acm.org/doi/abs/10.1007/978-3-031-09779-9_5)) measuring the compression quality.

The best place to check out usage of this utility is its help message, i.e., the output of `./bin/compressor_2d -h`:
```
Usage: ./bin/compressor_2d [OPTIONS] filename

Positionals:
  filename TEXT:FILE REQUIRED Input file to the compressor

Options:
  -h,--help                   Print this help message and exit


Input Specifications:
  --dims UINT x 2 REQUIRED    Dimensions of the input 2D slice. E.g., `--dims 128 128`
                              (The fastest-varying dimension appears first.)
  -d                          Specify that input data is in double type.
                              Data is treated as float by default.


Output Specifications:
  --out_bitstream TEXT        Output compressed bitstream
  --out_decomp_f TEXT         Output decompressed slice in single precision
  --out_decomp_d TEXT         Output decompressed slice in double precision
  --show_stats                Show statistics measuring the compression quality.


Compression Specifications (must choose one and only one):
  --bpp FLOAT                 Target bit-per-pixel to achieve.
  --pwe FLOAT                 Maximum point-wise error tolerance.
  --psnr FLOAT                Target PSNR to achieve.
```

## 2D Decompression

CLI utility `decompressor_2d` takes in a bitstream produced by `compressor_2d` and reconstructs a raw 2D slice in single- or double-precision floating point format. Again, the best place to check out usage of this utility is its help message, i.e., the output of `./bin/decompressor_2d -h`:

```
Usage: ./bin/decompressor_2d [OPTIONS] filename

Positionals:
  filename TEXT:FILE REQUIRED Input bitstream to the decompressor

Options:
  -h,--help                   Print this help message and exit


Output Specifications:
  -o TEXT                     Output filename
  -d                          Specify to output data in double type.
                              Data is output as float by default.
```

