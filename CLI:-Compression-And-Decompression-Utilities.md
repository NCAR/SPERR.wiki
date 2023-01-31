## 2D Compression And Decompression

CLI utility `compressor_2d` takes in a raw 2D slice in `float` or `double` format, and outputs a compact bitstream.
Optionally it can show the statics (PSNR, L-Infty, etc.) measuring the compression quality.

CLI utility `decompressor_2d` takes in a bitstream produced by `compressor_2d` and reconstructs a raw 2D slice in `float`
or `double` format.

The best place to check usage of these utilities is their help message, i.e., the output of `compressor_2d -h`. They're pasted here.

1. `compressor_2d` usage:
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
  --out_decomp_f TEXT         Output decompressed volume in single precision
  --out_decomp_d TEXT         Output decompressed volume in double precision
  --show_stats                Show statistics measuring the compression quality.


Compression Specifications (must choose one and only one):
  --bpp FLOAT                 Target bit-per-pixel to achieve.
  --pwe FLOAT                 Maximum point-wise error tolerance.
  --psnr FLOAT                Target PSNR to achieve.
```

2. `decompressor_2d` usage:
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

## 3D Compression And Decompression

CLI utility `compressor_3d` takes in a raw 3D volume in `float` or `double` format, and outputs a compact bitstream.
Optionally it can show the statics (PSNR, L-Infty, etc.) measuring the compression quality.

CLI utility `decompressor_3d` takes in a bitstream produced by `compressor_3d` and reconstructs a raw 3D volume in `float`
or `double` format.

The best place to check usage of these utilities is their help message, i.e., the output of `compressor_3d -h`. They're pasted here.

1. `compressor_3d` usage:
```
Usage: ./bin/compressor_3d [OPTIONS] filename

Positionals:
  filename TEXT:FILE REQUIRED Input data file to the compressor

Options:
  -h,--help                   Print this help message and exit


Input Specifications:
  --dims UINT x 3 REQUIRED    Dimensions of the input volume. E.g., `--dims 128 128 128`
                              (The fastest-varying dimension appears first.)
  -d                          Specify that input data is in double type.
                              Data is treated as float by default.


Output Specifications:
  --out_bitstream TEXT        Output compressed bitstream
  --out_decomp_f TEXT         Output decompressed volume in single precision
  --out_decomp_d TEXT         Output decompressed volume in double precision
  --show_stats                Show statistics measuring the compression quality.


Execution Specifications:
  --chunks UINT x 3           Dimensions of the preferred chunk size. Default: 256 256 256
                              (Volume dims don't need to be divisible of these chunk dims.)
  --omp UINT                  Number of OpenMP threads to use.


Compression Specifications (must choose one and only one):
  --bpp FLOAT                 Target bit-per-pixel to achieve.
  --pwe FLOAT                 Maximum point-wise error tolerance.
  --psnr FLOAT                Target PSNR to achieve.
```

2. `decompressor_3d` usage:
```
Usage: ./bin/decompressor_3d [OPTIONS] input_filename

Positionals:
  input_filename TEXT:FILE REQUIRED
                              Input bitstream to the decompressor

Options:
  -h,--help                   Print this help message and exit


Output Specifications:
  -o TEXT REQUIRED            Output filename


Execution Specifications:
  -d                          Specify to output data to be in double type.
                              Data is output as float by default.


Decompression Options:
  --omp UINT                  Number of OpenMP threads to use.
```