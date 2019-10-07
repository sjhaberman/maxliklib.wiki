## logmean1.cpp

logmean1.cpp finds the log likelihood component and associated first derivative for a log-linear parameterization in which &beta; is the real number such that exp(&beta;) is the expectation of a Poisson random variable *Y* such that the probability *P(Y=0)* that *Y=0* is less than 1.


The function declaration is

fd1 logmean1(int y, double beta)

The struct fd1 has elements value and der1.  Here value is the log likelihood component and der1 is the first derivative.  The variable y is the nonnegative integer response value, and beta is the parameter &beta;.
