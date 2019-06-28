## probit.cpp
probit.cpp finds the log likelihood component and associated first and second derivative for a Bernoulli variable with a probability of the value 1 equal to &Phi;(&beta;) for some real &beta;, where &Phi; is the cumulative distribution function of a standard normal random variable.


The function declaration is

fd2 probit(int y, double beta)

The struct fd2 has elements value, der1, and der2.  Here value is the log likelihood component and der1 and der2 are the respective first and second derivatives.  The integer y is the response of 0 or 1, and beta is the parameter &beta;.
