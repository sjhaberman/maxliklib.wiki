## lwm.cpp
lwm.cpp finds the probability mass function of the sum *Y* of *n* mutually independent  random variables *X*<sub>*i*</sub>, 0&leq;*i*<*n* with integer values from 0 to c(i)-1 for an integer c(i)>1.  The basic algorithm appears in the 1995 paper of David Thissen, Mary Pommerich, Kathleen Billeaud, and Valerie S. L. Williams, "Item response theory for scores on tests including polytomous items with ordered responses" from _Applied Psychological Measurement_, 19, 39-49. https://doi.org/10.1177/014662169501900105.


The function declaration is

vec lw(int n,vec p[])

The array p of vectors has *n* members.  Each member *i* is a vector with c(i) nonnegative elements with sum 1, where element *i* is the probability that *X*<sub>*i*</sub> is *i*. has dimension *n* and has elements that are between 0 and 1.  The function lwm.cpp returns a vector of dimension equal to 1-*n* plus the sum of the c(i). The Armadillo library is used.
