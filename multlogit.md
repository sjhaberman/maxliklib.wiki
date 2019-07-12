## multlogit.cpp
The function multlogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a nonnegative integer-valued random variable with values from 0 to *r-1* and a probability of the nonnegative integer value *y<r* proportional to exp(&beta;(y)) for some vector &beta; of dimension *r*.

The function declaration is

fd2v logit(int y, vec beta)

The struct fd2v has elements value, grad, and hess.  Here for a response equal to the nonnegative integer y<r, value is the log likelihood component at &beta;, grad is the corresponding component gradient, and hess is the corresponding Hessian matrix.  The function uses the Armadillo library.
