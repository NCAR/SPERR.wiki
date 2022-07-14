
SPERR compressors can take in a parameter `q` as its quality control by using the `--qz` CLI parameter.
This number, however, isn't intuitive.
This page describes what `q` is, what effect it has on compression.

### What Is Parameter `q`

Quantization level `q` is an integer parameter that dictates to what granularity wavelet coefficients are quantized to;
the smaller `q` is, the finer the granularity is.
For example, if `q=0`, then the granularity is `2^^q=1`.
At this point, all wavelet coefficients greater than 1 are recorded and
quantized.
In this example, for any coefficient greater than 1, the maximum quantization
error is actually 0.5, half of the granularity.
Of course, `q` can be negative integers too to support finer granularity.

### How Does `q` Impact Compression

A smaller `q` indicates finer granularity, which leads to 1) more wavelet
coefficients are recorded, and 2) every recorded wavelet coefficient
has less quantization error.
Both these factors yield a more accurate wavelet compression.
The downside of a smaller `q` is that it requires more storage, leading to
less compression.
A bigger `q`, on the other hands, indicates coarser granularity and more error
in the output of wavelet compression.
