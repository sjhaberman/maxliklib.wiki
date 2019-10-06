## gumbel0.cpp

gumbel0.cpp finds the log likelihood component  at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd0bv gumbel0(double y,vec beta)

The struct fd0bv has double element value and bool element fin.  The log likelihood component is value.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale0.cpp, and gumbel00.cpp are required.
