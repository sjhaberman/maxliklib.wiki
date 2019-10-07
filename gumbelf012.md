## gumbelf012.cpp
gumbelf012.cpp finds the distribution function and associated first and second derivative at a real number *y* for a standard Gumbel distribution with density exp[-y-exp(-*y*)] at *y*.


The function declaration is

fd2 gumbelf012(double y)

The struct fd2 has elements value, der1, and der2.  The distribution function is returned in value, der1 is the first derivative, and der2 is the second derivative.
