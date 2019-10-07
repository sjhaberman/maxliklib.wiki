## logit0.cpp

logit0.cpp finds the log likelihood component for a logit parameterization in which &beta; is the real number such that 1/[1+exp(-&beta;)] is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where 0<P(Y=1)<1.


The function declaration is

double logit0(int y, double beta)

The variable y is the response value of 0 or 1, and beta is the parameter &beta;.
