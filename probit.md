## probit.cpp
probit.cpp finds the log likelihood component and associated first and second derivative for a probit parameterization in which &beta; is the real number such that &Phi(&beta;) is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where 0<P(Y=1)<1 and &Phi; is the cumulative distribution of a standard normal random variable.


The function declaration is

fd2 probit(int y, double beta)

The struct fd2 has elements value, der1, and der2.  Here value is the log likelihood component and der1 and der2 are the respective first and second derivatives.  The integer y is the response of 0 or 1, and beta is the parameter &beta;.  The Armadillo library is required.
