## cloglog1.cpp
cloglog1.cpp finds the log likelihood component and associated first  derivative for a complementary log-log parameterization in which &beta; is the real number such that 1-exp(-exp(&beta;)) is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where *0<P(Y=1)<1*.


The function declaration is

fd1 cloglog1(int y, double beta)

The struct fd1 has elements value and der1.  Here value is the log likelihood component and der1 is the first derivative.  The integer y is the response of 0 or 1, and beta is the parameter &beta;.
