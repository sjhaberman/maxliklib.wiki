## probit0.cpp

probit0.cpp finds the log likelihood component  for a probit parameterization in which &beta; is the real number such that &Phi(&beta;) is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where 0<P(Y=1)<1 and &Phi; is the cumulative distribution of a standard normal random variable.


The function declaration is

double probit0(int y, double beta)

The integer y is the response of 0 or 1, and beta is the parameter &beta;.  The Armadillo library is required.
