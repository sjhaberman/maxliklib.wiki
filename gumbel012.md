## gumbel012.cpp
gumbel012.cpp finds the log density and associated first and second derivative at a real number *y* for a standard gumbel distribution with density exp[-y-exp(-*y*)] at *y*.


The function declaration is

fd2 gumbel012(double y)

The struct fd2 has elements value, der1, and der2.  The log density is returned in value, der1 is the first derivative, and der2 is the second derivative.  The Armadillo library is required.
