## logistic01.cpp

logistic01.cpp finds the log density and associated first  derivative at a real number *y* for a standard logistic distribution with density 1/[1+exp(-*y*)] at *y*.


The function declaration is

fd1 logistic01(double y)

The struct fd1 has elements value and der1.  The log density is returned in value, and der1 is the first derivative.  The Armadillo library is required.
