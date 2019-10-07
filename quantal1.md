## quantal1.cpp

quantal1.cpp finds the log likelihood component and associated first  derivative for a Bernoulli or Poisson variable for some real &beta;.


The function declaration is

fd1 quantal1(int y, double beta)

The struct fd1 has elements value and der1.  Here value is the log likelihood component, and der1 is the first derivative.  The variable y is the integer response value, and beta is the parameter &beta;.  The distribution is determined by the external char variable choice.  If choice is 'L', quantal1(y,beta) is equal to logit1(y,beta).  If choice is 'P', quantal1(y,beta) is equal to probit1(y,beta).  If choice is 'C', quantal1(y,beta) is equal to cloglog1(y,beta).  If choice is 'M', then quantal1(y,beta) is logmean1(y,beta).  The function quantal1.cpp requires cloglog1.cpp, logit1.cpp, probit1.cpp, and logmean1.cpp.  The Armadillo library is required.
