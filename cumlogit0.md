## cumlogit0.cpp

cumlogit0.cpp finds the log likelihood component  for a cumulative logit parameterization.  For a positive integer *r>1*, let *Y* be a polytomous random variable with integer values from 0 to *r-1* such that, for each nonnegative integer *y<r*, the probability is positive that *Y=y*.  Let *P(Y&geq;y)* be the probability that *Y&geq;y*.  Then &beta; is the vector of dimension *r-1* such that, for *y* a nonnegative integer less than *r-1*, 1/[1+exp(-&beta;(*y*))] is the ratio *P(Y&geq;y+1)/P(Y&geq;y)*.


The function declaration is

double cumlogit0(int y, vec beta)

The nonnegative integer y is less than *r*, and beta is the parameter &beta;.  The Armadillo library is used by cumlogit0.cpp.
