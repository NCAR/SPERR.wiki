## SPERR Static Library
If this project is configured to generate a static library, `libSPERR.a` will be
produced, and `make install` will install it together with SPERR headers to
the user-specified install directory.
In this case, a project that uses SPERR will only need to
1. include necessary SPERR headers, and
2. compile its source code together with `libSPERR.a`.

### Makefile Configuration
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
ZSTD_LIB = ${SPERR_DIR}/lib/libzstd.a
SPERR_INC = ${SPERR_DIR}/include

main.out: main.cpp ${SPERR_LIB} ${ZSTD_LIB}
  g++ ${FLAGS} -o $@ $^ -I${SPERR_INC} -fopenmp
```


## SPERR Dynamic Library
If this project is configured to generate a dynamic library, `libSPERR.so` or
`libSPERR.dylib` will be produced and installed at the user-specified location.
In this case, a project that uses SPERR will need to
1. include necessary SPERR headers, and
2. configure the linker to include the SPERR library path in its `rpath` attribute.

### Makefile Configuration
The following example Makefile demonstrates how to integrate SPERR into a program `main.cpp`.

```Makefile
SPERR_DIR = /path/to/SPERR/install/directory

main.out: main.cpp
  g++ ${FLAGS} -o $@ $^ -I${SPERR_DIR}/include -L${SPERR_DIR}/lib -Wl,-rpath,${SPERR_DIR}lib -lSPERR
```
