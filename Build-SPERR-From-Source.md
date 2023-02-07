## Basic Steps

SPERR is written in C++ and uses CMake to configure. 
On a system with a modern C++ compiler that supports C++17 standard (e.g., GCC>=8.0), 
the configuration and build steps look like
```bash
cmake /path/to/the/source/directory
make -j 4
ctest .        # run a set of unit tests
make install   # install static or dynamic libraries
```
The build system also benefits from an internet access, as CMake needs to download and build a few _optional_ dependencies as listed below.
Note that the user does *not* need to build these dependencies manually; CMake handles it. 
- [Google Test](https://github.com/google/googletest) to compile the unit tests, 
- [CLI11](https://github.com/CLIUtils/CLI11) to parse command line options, and 
- [ZSTD](https://facebook.github.io/zstd/) to provide an extra layer of compression.

A successful build will indicate `100% tests passed` in the `ctest` step. 


## Build Configurations

There are a few useful build configurations which can be toggled on or off using CMake.

1. `BUILD_CLI_UTILITIES`: to build a set of command line utilities. **Default: ON**.
2. `BUILD_SHARED_LIBRARIES`: build shared libraries instead of static ones. **Default: ON**.
2. `BUILD_UNIT_TESTS`: to build a set of unit tests. **Default: ON**.
3. `USE_OLDER_GTEST`: when building unit tests, whether to use an older version (`1.10.0`) of GoogleTest framework. **Default: OFF**.
    - The unit test framework, GoogleTest, can be tricky to compile with certain compiler/standard library combinations. 
      Try using an older version of GoogleTest, or even disable it if the latest one fails to build.
1. `USE_ZSTD`: the output bitstream of SPERR can optionally further go through a step of ZSTD lossless compression. **Default: ON**.
    - ZSTD can provide a further size reduction of ~5% without obvious performance hit.
    - `USE_BUNDLED_ZSTD`: has effect only if `USE_ZSTD` is on. If turned off, then SPERR links to system ZSTD. **Default: ON**.
1. `USE_OMP`: use OpenMP to parallelize 3D compression and decompression. **Default: ON**.
   - MacOS does not ship OpenMP by default, so it's useful to turn it off. 
3. `CMAKE_INSTALL_PREFIX`: where to install the SPERR library as well as its utility programs after build.

 

