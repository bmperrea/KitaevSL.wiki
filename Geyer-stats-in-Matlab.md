initseq and initseq_vec are directly translated from the R contributed CRAN package [mcmc](https://github.com/cjgeyer/mcmc) by Charles Geyer, which computes his initial sequence variance estimators following [Geyer 1992](http://www.jstor.org/stable/2246094).

## Usage:

`[gamma_0,gamma_pos,gamma_dec,gamma_con,var_pos,var_dec,var_con] = initseq(x)`

x must be a double vector. Otherwise you can call `initseq(double(x))`.
See the help information in the [initseq.m](https://github.com/bmperrea/KitaevSL/blob/master/geyer_stats/initseq.m) file.

`[var_pos,var_dec,var_con,gamma_0] = initseq_vec(x)`

x must be a double matrix, and it applies the estimators to each column, returning row vectors.
See the help information in the [initseq_veq.m](https://github.com/bmperrea/KitaevSL/blob/master/geyer_stats/initseq_vec.m) file.

To compile these on your own machine simply run `mex initseq_vec.c`

Note that although `initseq_vec` will run on columns of a matrix, it is not any faster than a simple loop over the columns.
In practice, one usually runs the analysis on batch means. If performance becomes an issue you may find it faster to compute batch means on the fly before giving them to `initseq`. This can be achieved simply by 
`initseq(mean(reshape(x, 100, numel(x)/100 ))) * 100` , where we have made batches of size 100, and the length `numel(x)` must be divisible by 100. See also the [`initseq_batch` Matlab function](https://github.com/bmperrea/KitaevSL/blob/master/geyer_stats/initseq_batch.m) which allows you to set a limit on the number of batches.