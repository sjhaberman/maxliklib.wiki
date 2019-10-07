## logistic01.cpp

logistic0.cpp finds the log likelihood component  at a real number *y* for a random variable with density g(&beta;(0)+&beta;(1)*y*)&beta;(1), where g is the density of the standard logistic distribution.  The component &beta;(1) should be positive.


The function declaration is

fd0bv logistic0(double y,vec beta)

The struct fd0bv has double element value  and bool element fin.  The log likelihood component is value.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale0.cpp, and logistic00.cpp are required.
