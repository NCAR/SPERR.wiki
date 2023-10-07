## 3D Volumes

The C++ class [`SPERR3D_OMP_C`](https://github.com/NCAR/SPERR/blob/main/include/SPERR3D_OMP_C.h) and [`SPERR3D_OMP_D`](https://github.com/NCAR/SPERR/blob/main/include/SPERR3D_OMP_D.h) provide 3D compression and decompression abilities respectively. The [source file for `sperr3d`](https://github.com/NCAR/SPERR/blob/main/utilities/sperr3d.cpp) is the best place to see their usage.

In specialized scenarios where 1) a *large* number of small volumes to be compressed, and 2) the dimensions of these small volumes are known, one might use class [`SPECK3D_FLT`](https://github.com/NCAR/SPERR/blob/main/include/SPECK3D_FLT.h) instead. The major benefit is a smaller header (~20 byte difference) for each volume.

## 2D Slices

The C++ class [`SPECK2D_FLT`](https://github.com/NCAR/SPERR/blob/main/include/SPECK2D_FLT.h) is responsible for 2D SPERR compression and decompression. The [source file for `sperr2d`](https://github.com/NCAR/SPERR/blob/main/utilities/sperr2d.cpp) is the best place to see its usage.