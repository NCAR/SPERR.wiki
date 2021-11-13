## SPERR Static Library
As of Nov 13 2021, SPERR compiles as a static library `libSPERR.a`, and `make install` will install this static
library together with SPERR headers to a user-specified install directory.
With this in mind, a project that uses SPERR will only need to 
1. include necessary SPERR headers, and
2. compile its source code with `libSPERR.a`.

### Makefile Configurations
The following example Makefile demonstrates how to integrate SPERR into a program `main.cpp`.

```Makefile
SPERR_DIR = /path/to/SPERR/install/directory
SPERR_LIB = ${SPERR_DIR}/lib/libSPERR.a
SPERR_INC = ${SPERR_DIR}/include

main.out: main.cpp ${SPERR_LIB}
  g++ ${FLAGS} -o $@ $^ -I${SPERR_INC} -fopenmp
```

Note that link option `-fopenmp` (or equivalent ones for other compilers) is also needed 
even if `main.cpp` doesn't use OpenMP, because SPERR uses OpenMP internally.

In the case where SPERR is compiled with ZSTD enabled, then one needs to compile `main.cpp`
with both `libSPERR.a` and `libzstd.a`, as the following example shows.

```Makefile
SPERR_DIR = /path/to/SPERR/install/directory
SPERR_LIB = ${SPERR_DIR}/lib/libSPERR.a
ZSTD_LIB = ${SPERR_DIR}/lib/libzstd.a    # ZSTD needs to be included in compilation
SPERR_INC = ${SPERR_DIR}/include

main.out: main.cpp ${SPERR_LIB} ${ZSTD_LIB}
  g++ ${FLAGS} -o $@ $^ -I${SPERR_INC} -fopenmp
```