## Basic Steps

SPERR is written in C++ and uses CMake to configure. 
On a system with a modern C++ compiler that supports C++17 standard (e.g., GCC>=8.0), 
the configuration and build steps look like
```bash
cmake /path/to/the/source/directory
make -j 4
ctest --test-dir test_scripts/ # run a set of unit tests
make install                   # install static or dynamic libraries
```
The build system should also have internet access, as CMake needs to download and build a few dependencies:
- [Google Test](https://github.com/google/googletest) to compile the unit tests, 
- [CLI11](https://github.com/CLIUtils/CLI11) to parse command line options, and 
- [ZSTD](https://facebook.github.io/zstd/) to provide an extra layer of compression.

A successful build will indicate `100% tests passed` in the `ctest` step. 

## Size-Bounded or PWE-Bounded

SPERR can perform either _size-bounded_ or _point-wise-error-bounded (PWE-bounded)_ compression. 
This choice of compression mode is specified during CMake configuration and compilation. 
I.e., a set of binaries compiled with size-bounded specification can **only** perform size-bounded compression,
and vice versa.

CMake variable `QZ_TERM` controls this option:
- when set `QZ_TERM=ON`, SPERR compiles in PWE-bounded mode (default setting);
- when set `QZ_TERM=OFF`, SPERR compiles in size-bounded mode. 

This setting can be changed during CMake configuration:
- with cmake, one can pass in flags `-DQZ_TERM=OFF` or `-DQZ_TERM=ON`;
- with ccmake, one can use keyboard to toggle the `QZ_TERM` option to be on or off.

## Other Build Configurations

There are a few other useful build configurations which can be toggled on or off using CMake.

1. `BUILD_CLI_UTILITIES`: to build a set of command line utilities. **Default: ON**.
2. `BUILD_SHARED_LIBRARIES`: build shared libraries instead of static ones. **Default: OFF**.
2. `BUILD_UNIT_TESTS`: to build a set of unit tests. **Default: ON**.
3. `USE_OLDER_GTEST`: when building unit tests, whether to use an older version (`1.10.0`) of GoogleTest framework. **Default: OFF**.
    - The unit test framework, GoogleTest, can be tricky to compile with certain compiler/standard library combinations. 
      Try using an older version of GoogleTest, or even disable it if the latest one fails to build.
1. `USE_ZSTD`: the output bitstream of SPERR can optionally further go through a step of ZSTD lossless compression. **Default: OFF**.
    - ZSTD can provide a further size reduction of ~5% without obvious performance hit.
1. `USE_OMP`: use OpenMP to parallelize 3D compression and decompression. **Default: ON**.
3. `CMAKE_INSTALL_PREFIX`: where to install the SPERR library as well as its utility programs after build.

 


## Compilation Tests

This code has seen successful compilations using GCC on multiple platforms.
However, the author has only seen limited success compiling with other compilers (Intel and Nvidia, etc.).
These attempts are documented here.

Name | Version  | OS | SPERR Core Library | SPERR CLI Utilities | Unit Tests | Notes
-----|-----|--------|--------------------|---------------------|-------------|-----
**LLVM Clang** | 12.0 | Ubuntu 20.04 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**LLVM Clang** | 13.0 | macOS Monterey | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**Apple Clang** | 13.0 | macOS Big Sur | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | Need to turn off OpenMP. 
**GCC** | 8.3 | Raspbian Buster | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | Novel architecture: armv7l
**GCC** | 9.3 | Ubuntu 20.04 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**GCC** | 11.2 | macOS Big Sur | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**GCC** | 11.1 | CentOS 7 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**GCC** | 10.1.0 | SLES 12 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | SLES: SUSE Linux Enterprise Server
**Cray** | 11.0 | SLES 15 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**Intel oneAPI** | 2021.4 | Ubuntu 20.04 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
**Intel oneAPI** | 2021.2 | CentOS 7  | :heavy_check_mark: | :heavy_check_mark: | :x: | GoogleTest forces unrecognized linker options treated as errors.
**Intel Classic** | 19.1.1 | CentOS 7 | :x: | N/A | N/A | It uses system `libstdc++` (4.8.5), which fails at compile time. Another machine with newer `libstdc++` will likely fix the problem.
**Nvidia** | 21.9 | CentOS 7 | :heavy_check_mark: | :x: | :x: | It uses system `libstdc++` (4.8.5), which has link time errors. Another machine with newer `libstdc++` will likely fix the problem.


Note: The following C++ program prints out the C++ version that the current compilation supports.
```c++
#include <iostream>

int main()
{
  std::cout << __cplusplus << std::endl;
  // Definition can be found: https://en.cppreference.com/w/cpp/preprocessor/replace
}
```
 