## cumprobit1.cpp

cumprobit1.cpp finds the log likelihood component and associated gradient  for a cumulative probit model.  For a positive integer *r>1*, let *Y* be a polytomous random variable with integer values from 0 to *r-1* such that, for each nonnegative integer *y<r*, the probability is positive that *Y=y*.  Let *P(Y&geq;y)* be the probability that *Y&geq;y*.  Let &Phi; be the cumulative distribution function of a standard normal random variable. Then &beta; is the vector of dimension *r-1* such that, for *y* a nonnegative integer less than *r-1*, &Phi;(&beta;(*y*)) = *P(Y&geq;y+1)/P(Y&geq;y)*.

The function declaration is

fd1v cumprobit1(int y, vec beta)

The struct fd1v has elements value and grad.  Here value is the log likelihood component, and grad is the corresponding gradient.    The nonnegative integer y is less than *r*, and  beta is the parameter &beta;.  The Armadillo library is used by cumprobit1.cpp.
