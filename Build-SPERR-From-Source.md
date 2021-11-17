## Basic Steps

SPERR is written in C++ and uses CMake to configure. 
On a system with a modern C++ compiler that supports C++17 standard (GCC>=8.0, Clang>=5.0, VS>=2017, ICC>=19.0, etc.), 
the configuration and build steps look like
```bash
cmake /path/to/the/source/directory
make -j 4
ctest --test-dir test_scripts/ # run a set of unit tests
make install                   # installs static libraries
```
The build system should also have internet access, as CMake needs to download and build a few dependencies:
- [Google Test](https://github.com/google/googletest) to compile the unit tests, 
- [CLI11](https://github.com/CLIUtils/CLI11) to parse command line options, and 
- [ZSTD](https://facebook.github.io/zstd/) to provide an extra layer of compression.

A successful build will indicate `100% tests passed` in the `make test` step. 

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

1. `USE_ZSTD`: the output bitstream of SPERR can optionally further go through one step of lossless compression, 
which provides a further size reduction of ~5% without obvious performance hit.
Default: OFF.
2. `BUILD_UNIT_TESTS`: to build a set of unit tests or not. Default: On. 
3. `CMAKE_INSTALL_PREFIX`: where to install the SPERR library as well as its utility programs after build.
 