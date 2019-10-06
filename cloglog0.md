## cloglog0.cpp

cloglog.cpp finds the log likelihood component for a complementary log-log parameterization in which &beta; is the real number such that 1-exp(-exp(&beta;)) is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where *0<P(Y=1)<1*.


The function declaration is

double cloglog0(int y, double beta)

The integer y is the response of 0 or 1, and beta is the parameter &beta;.
