## quantal.cpp
quantal.cpp finds the log likelihood component and associated first and second derivative for a Bernoulli or Poisson variable for some real &beta;.


The function declaration is

fd2 quantal(int y, double beta)

The struct fd2 has elements value, der1, and der2.  Here value is the log likelihood component and der1 and der2 are the respective first and second derivatives.  The variable y is the integer response value, and beta is the parameter &beta;.  The distribution is determined by the external char variable choice.  If choice is 'L', quantal(y,beta) is equal to logit(y,beta).  If choice is 'P', quantal(y,beta) is equal to probit(y,beta).  If choice is 'C', quantal(y,beta) is equal to cloglog(y,beta).  If choice is 'M', then quantal(y,beta) is logmean(y,beta).  The function quantal.cpp requires cloglog.cpp, logit.cpp, probit.cpp, and logmean.cpp.
The Armadillo library is required.
