## Dependencies
* A C++ compiler and standard libraries that support C++17;
* An internet connection (SPERR fetches and compiles every other dependency.)

## Basic Steps
1. Clone the repo: `git clone https://github.com/NCAR/SPERR.git`
2. Create a build directory: `mkdir -p SPERR/build && cd SPERR/build`
3. Configure and build SPERR: `cmake .. && make -j 4`
4. Sanity check: `ctest .`

A successful build should have all tests passed.

## Additional CMake Configurations
1. `USE_OMP`: enable OpenMP or not (useful on MacOS);
2. `USE_ZSTD`: enable an additional step of ZSTD lossless compression or not.
   - `USE_BUNDLED_ZSTD`: has effect only if `USE_ZSTD` is on. 
     * If `USE_BUNDLED_ZSTD=ON`, then SPERR builds ZSTD of its own and links to it.
     * If `USE_BUNDLED_ZSTD=OFF`, then SPERR links to the system ZSTD.
3. `BUILD_CLI_UTILITIES`: if turned off, then only the SPERR library is built.
4. `BUILD_UNIT_TESTS`: if turned off, then no unit test is built.

