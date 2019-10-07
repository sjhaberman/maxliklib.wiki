## gumbelf01.cpp

gumbelf01.cpp finds the distribution function and associated first  derivative at a real number *y* for a standard Gumbel distribution with density exp[-y-exp(-*y*)] at *y*.


The function declaration is

fd1 gumbelf01(double y)

The struct fd1 has elements value and der1.  The distribution function is returned in value, and der1 is the first derivative.
