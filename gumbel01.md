## gumbel01.cpp

gumbel01.cpp finds the log density and associated first  derivative at a real number *y* for a standard Gumbel distribution with density exp[-y-exp(-*y*)] at *y*.


The function declaration is

fd1 gumbel01(double y)

The struct fd1 has elements value and der1.  The log density is returned in value, and der1 is the first derivative.
