## logmean.cpp
logmean.cpp finds the log likelihood component and associated first and second derivative for a log-linear parameterization in which &beta; is the real number such that exp(&beta;) is the expectation of a Poisson random variable *Y* such that the probability *P(Y=0)* that *Y=0* is less than 1.


The function declaration is

fd2 logmean(int y, double beta)

The struct fd2 has elements value, der1, and der2.  Here value is the log likelihood component and der1 and der2 are the respective first and second derivatives.  The variable y is the nonnegative integer response value, and beta is the parameter &beta;.
