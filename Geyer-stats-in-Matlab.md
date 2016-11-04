initseq and initseq_vec are directly translated from the R contributed CRAN package [mcmc](https://github.com/cjgeyer/mcmc) by Charles Geyer, which computes his initial sequence variance estimators following [Geyer 1992](http://www.jstor.org/stable/2246094).

Usage:

'function [gamma_0,gamma_pos,gamma_dec,gamma_con,var_pos,var_dec,var_con] ...
    = initseq(x)'

See the help information in the [initseq.m](https://github.com/bmperrea/KitaevSL/blob/master/geyer_stats/initseq.m) file.

`[var_pos,var_dec,var_con,gamma_0] = initseq_vec(x)`

See the help information in the [initseq_veq.m](https://github.com/bmperrea/KitaevSL/blob/master/geyer_stats/initseq_vec.m) file.

To compile these on your own machine simply run 'mex initseq_vec.c'

Note that although 'initseq_vec' will run on columns of a matrix, it is not any faster than a simple loop over the columns.
