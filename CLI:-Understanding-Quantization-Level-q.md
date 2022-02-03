## Overview

In its point-wise error (PWE) bounded compression mode, SPERR requires a special
parameter: quantization level `q`.
This page describes what it is, what effect it has on compression, and how to
choose an appropriate `q`.

### What Is Parameter `q`

Quantization level `q` is an integer parameter that is required in SPERR's
_PWE-bounded_ compression mode.
It dictates to what granularity wavelet coefficients are quantized to;
the smaller `q` is, the finer the granularity is.
For example, if `q=0`, then the granularity is `2^^q=1`.
At this point, all wavelet coefficients greater than 1 are recorded and
quantized as values 1.5, 2.5, 3.5, and so on.
In this example, for any coefficient greater than 1, the maximum quantization
error is actually 0.5, half of the granularity.
Of course, `q` can be negative integers too to support finer granularity.

### How Does `q` Impact Compression

A smaller `q` indicates finer granularity, which leads to 1) more wavelet
coefficients are recorded, and 2) every recorded wavelet coefficient
has less quantization error.
Both these factors yield a more accurate wavelet compression.
In the PWE-bounded compression mode, it also means that less outliers are
yielded.
The downside of a smaller `q` is that it requires more storage, leading to
less compression.

A bigger `q`, on the other hands, indicates coarser granularity and more error
in the output of wavelet compression.
With respect to a specific PWE, more data points will become _outliers_.
In a word, the bigger `q`, the more compression.

### How To Choose An Appropriate `q`

With PWE-bounded SPERR compression, the goal is to have wavelet compression
handle _most_ data points without breaking the PWE requirement (i.e., reconstruct
them within the PWE bound), and have the outlier correction algorithm correct
a small amount of outliers.
`q` is a parameter to adjust the balance between wavelet compression and
outlier correction.
A smaller `q` shifts more work (and storage) to wavelet compression while
a bigger `q` shifts more work (and storage) outlier correction.
Our empirical experiments show that the sweet spot of the number of outliers
(in terms of smallest total storage) is at lower single-digit percentages.
That means, given a data set and a PWE bound, `q` should be selected so that only
1%, 2%, or 3% (and so on) of data points are outliers produced by wavelet
compression and need correction.

This [page](https://github.com/shaomeng/SPERR/wiki/CLI:-Exploring-Compression-Parameters-Using-probe_3d) has
an example of interactively adjusting `q` to find the optimal value.
