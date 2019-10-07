## logit1.cpp

logit1.cpp finds the log likelihood component and associated first  derivative for a logit parameterization in which &beta; is the real number such that 1/[1+exp(-&beta;)] is the probability *P(Y=1)* that  a  Bernoulli random variable *Y* is 1, where 0<P(Y=1)<1.


The function declaration is

fd1 logit1(int y, double beta)

The struct fd1 has elements value and der1.  Here value is the log likelihood component and der1 is the first  derivative.  The variable y is the response value of 0 or 1, and beta is the parameter &beta;.
