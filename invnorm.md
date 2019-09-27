## invnorm.cpp
invnorm.cpp finds the quantile function for a standard normal distribution.ta;.  The function &Phi; is the cumulative distribution function of the standard normal distribution, and *q* is a positive real number less than 1.

The function declaration is

double invnorm(double p)

The quantile function at p is returned.  The function invnorm.cpp requires existence of a double external variable pvalue and requires the Armadillo library, normf.cpp, nr.cpp, and all functions required by nr.cpp.
