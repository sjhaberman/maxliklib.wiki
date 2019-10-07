## probit1.cpp

probit1.cpp finds the log likelihood component and associated first derivative for a probit parameterization in which &beta; is the real number such that &Phi(&beta;) is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where 0<P(Y=1)<1 and &Phi; is the cumulative distribution of a standard normal random variable.


The function declaration is

fd1 probit1(int y, double beta)

The struct fd1 has elements value and der1.  Here value is the log likelihood component and der1 is the  first  derivative.  The integer y is the response of 0 or 1, and beta is the parameter &beta;.  The Armadillo library is required.
