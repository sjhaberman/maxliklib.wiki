## cumprobit.cpp
cumprobit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable *Y* with integer values from 0 to *r-1* for the integer *r>1*. For any nonnegative integer *i<r-1*, the probability that *Y=i+1* given that *Y>=i* is &Phi;(&beta;(i))) for some *r-1*-dimensional vector &beta; with element *i* equal to &beta;(i), where &Phi; is the cumulative distribution function of a standard normal random variable..


The function declaration is

fd2 cumprobit(int y, vec beta)

The struct fd2 has elements value, grad, and hess.  Here value is the log likelihood component, grad is the corresponding gradient, and hess is the corresponding Hessian matrix.    The integer y is a possible value of *Y* and  beta is the parameter &beta;.  The Armadillo library is used by cumprobit.cpp.
