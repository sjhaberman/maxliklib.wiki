## logisticf01.cpp

logisticf01.cpp finds the distribution function and associated first  derivative at a real number *y* for a standard logistic distribution with density 1/[1+exp(-*y*)] at *y*.


The function declaration is

fd1 logisticf01(double y)

The struct fd1 has elements value and der1.  The distribution function is returned in value, and der1 is the first derivative.
