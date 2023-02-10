## 3D Compression

CLI utility `compressor_3d` takes in a raw 3D volume in single- or double-precision floating point format, performs SPERR compression, and outputs the compact bitstream.
It can also output the compressed and then decompressed data volume for evaluation purposes.
Finally, it can calculate statistics (PSNR, L-Infty, and [Accuracy Gain](https://dl.acm.org/doi/abs/10.1007/978-3-031-09779-9_5)) 
measuring the compression quality.

As an example, the following command compresses the viscosity field from [Miranda](https://sdrbench.github.io/) specifying the point-wise error (PWE) tolerance as `1e-7`, and outputs a compressed bitstream (`viscosity.stream`) and a decompressed volume (`viscosity.decomp`):
```
shaomeng@nevada:build$ ./bin/compressor_3d -d --dims 384 384 256 --pwe 1e-7 --out_bitstream viscosity.stream --out_decomp_d viscosity.decomp --show_stats /home/shaomeng/Miranda/viscocity.d64 
Average BPP = 2.76562, PSNR = 161.024dB, L-Infty = 9.99999e-08, Accuracy Gain = 18.2697
Input data range = 2.62e+00 (-1.68e+00, 9.45e-01).
There were 362561 outliers, percentage of total data points = 0.96%.
Correcting them takes bpp = 9.33, percentage of total storage = 3.24%.
```

Finally, the best place to check out usage of this utility is its help message, i.e., the output of `./bin/compressor_3d -h`:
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

## 3D Decompression

CLI utility `decompressor_3d` takes in a bitstream produced by `compressor_3d` and reconstructs a raw 3D volume in single- or double-precision floating point format. Again, the best place to check out usage of this utility is its help message, i.e., the output of `./bin/decompressor_3d -h`:

```
Usage: ./bin/decompressor_3d [OPTIONS] input_filename

Positionals:
  input_filename TEXT:FILE REQUIRED
                              Input bitstream to the decompressor

Options:
  -h,--help                   Print this help message and exit


Output Specifications:
  -o TEXT REQUIRED            Output filename
  -d                          Specify to output data to be in double type.
                              Data is output as float by default.


Decompression Options:
  --omp UINT                  Number of OpenMP threads to use.
```