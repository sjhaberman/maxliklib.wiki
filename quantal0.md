## quantal0.cpp

quantal0.cpp finds the log likelihood component  for a Bernoulli or Poisson variable for some real &beta;.


The function declaration is

double quantal0(int y, double beta)

The variable y is the integer response value, and beta is the parameter &beta;.  The distribution is determined by the external char variable choice.  If choice is 'L', quantal0(y,beta) is equal to logit0(y,beta).  If choice is 'P', quantal0(y,beta) is equal to probit0(y,beta).  If choice is 'C', quantal0(y,beta) is equal to cloglog0(y,beta).  If choice is 'M', then quantal0(y,beta) is logmean0(y,beta).  The function quantal0.cpp requires cloglog0.cpp, logit0.cpp, probit0.cpp, and logmean0.cpp.  The Armadillo library is required.
