## normalf012.cpp
normalf012.cpp finds the distribution function and associated first and second derivative at a real number *y* for a standard normal distribution.


The function declaration is

fd2 normalf012(double y)

The struct fd2 has elements value, der1, and der2.  The distribution function is returned in value, der1 is the first derivative, and der2 is the second derivative.  The Armadillo library is required.
