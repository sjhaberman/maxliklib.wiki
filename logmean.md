## logmean.cpp
logmean.cpp finds the log likelihood component and associated first and second derivative for a Poisson variable with a mean of exp(&beta;) for some real &beta;.


The function declaration is

fd2 logmean(int y, double beta)

The struct fd2 has elements value, der1, and der2.  Here value is the log likelihood component and der1 and der2 are the respective first and second derivatives.  The variable y is the nonnegative integer response value, and beta is the parameter &beta;.
