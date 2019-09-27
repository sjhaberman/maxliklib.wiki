## normf.cpp
normf.cpp finds the log likelihood  and associated derivatives for a trivial probit case in which <i>q</i>log(&Phi;(&beta;))+(1-<i>q</i>)log(1-&Phi;(&beta;)) is maximized over &beta;.  The function &Phi; is the cumulative distribution function of the standard normal distribution, and *q* is a positive real number less than 1.

The function declaration is

fd2 normf(double beta)

The struct fd2 has double element value, double element der1, and double element der2.  Here value is the value of the function maximized at beta, der1 is the corresponding first derivative, and der2 is the corresponding second derivative.  The variable *q* is in an external double variable pvalue.  The Armadillo library is used.  The function normf.cpp is used in invnorm.cpp for computation of the quantile function for the standard normal distribution.
