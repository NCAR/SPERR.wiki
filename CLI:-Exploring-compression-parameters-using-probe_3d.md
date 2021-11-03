## Overview

SPERR's command line utility `probe_3d` aims to enable users explore compression parameters
by providing various error measures (PSNR, RMS, L-Infinity, etc.) at each compression setting.
Users are expected to locate the most suitable parameters for a particular data set and intended analyses
using `probe_3d`, and then use them in the compression program `compressor_3d`.

## Size-bounded Mode

In its size-bounded mode, `probe_3d` has the following help page, which explains each parameter
and specifies which ones are required:

[[images/probe_3d_help.png]] .

Using one variable (`./test_data/wmag128.float`) as an example, one can use the following command
to examine what the compression quality is using 4 BPP:

```bash
./bin/probe_3d --dims 128 128 128 --bpp 4.0 ../test_data/wmag128.float
```

which will produce output that contains the compression time and error statistics:

[[images/probe_3d_output.png]] .

At this point, the user can choose to test another BPP value,
write out the reconstruction with the current settings, or quit the program,
as the prompt suggests.

## PWE-bounded Mode

In its PWE-bounded mode, `probe_3d` has the following help page, which explains each parameter
and specifies which ones are required:

[[images/probe_3d_help2.png]] .

A very immediate objective of using `probe_3d` in PWE-bounded mode is to find a good
[quantization level `q`](https://github.com/shaomeng/SPERR/wiki/SPERR-parameter:-quantization-level-q)
given the variable and error tolerance.
Here "good" often means the lowest average BPP, and can also mean a combination between low BPP and
low average error, as the example below shows.
When `q` is not specified, the program picks a value to start with, and the user makes adjustments
until the best `q` is found.
Using one variable (`./test_data/wmag128.float`) as an example, one can use the following command
to test how much compression is achieved with an error tolerance `t=0.1`:

```bash
./bin/probe_3d --dims 128 128 128 -t 0.1 ../test_data/wmag128.float
```

which produces output:

[[images/probe_3d_q1.png]] .

Note that besides usual error statistics and time, it also contains statistics about *outliers*,
which are data points that need to be corrected to be within the error tolerance of 0.1.
In this example, there are ~28% data points needed correction, and the correction bitstream takes
~25.8% of all storage.

As explained [here](https://github.com/shaomeng/SPERR/wiki/SPERR-parameter:-quantization-level-q),
quantization level `q` controls the balance between storage allocated to regular SPECK coding and
outlier coding, and the lowest average BPP is most likely achieved when there are are only
1% to 3% data points need to be corrected (outliers).
So at this point, the users would want to test other `q` values that are smaller
than the current value, `q=-2`.

Test results with a few different `q` values are summarized in the table below.

Q value | Pct of Outliers |Maximum PWE|Average BPP | PSNR | RMSE
--------|-----------------|-----------|------------|------|-----
-2      | 27.96           | 1.0e-1    | 6.68       | 77.95| 4.83e-2
-3      | 2.54            | 1.0e-1    | 6.31       | 79.61| 3.99e-2
-4      | 0.00            | 1.0e-1    | 7.11       | 85.33| 2.06e-2

The results show that compared to the initial value `q=-2`, a smaller value `q=-3`
uses less storage overall (`BPP=6.31` vs. `BPP=6.68`) and introduces less overall
error (`PSNR=79.61` vs. `PSNR=77.95`), so `q=-3` is a clear winner.
An even smaller value, `q=-4`, will increase the overall storage cost to
`BPP=7.11`, but at the same time, it further reduces the overall error to
`PSNR=85.33`.
Should one use `q=-3` or `q=-4`? It's application-dependent at this point.
