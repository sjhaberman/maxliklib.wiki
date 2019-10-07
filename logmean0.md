## logmean0.cpp

logmean0.cpp finds the log likelihood component  for a log-linear parameterization in which &beta; is the real number such that exp(&beta;) is the expectation of a Poisson random variable *Y* such that the probability *P(Y=0)* that *Y=0* is less than 1.


The function declaration is

double logmean0(int y, double beta)

The variable y is the nonnegative integer response value, and beta is the parameter &beta;.
