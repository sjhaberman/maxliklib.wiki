## normal0.cpp

normal0.cpp  finds the log likelihood component   at a real number *y* for a random variable distributed as &phi;(&beta;(0)+&beta;(1)*y*)&beta;(1), where &phi; is the standard normal density, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

double fd0bv(double y,vec beta)

The struct fd0bv has double element value  and bool element fin.  The log likelihood component is value.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale0.cpp, and normal00.cpp are required.
