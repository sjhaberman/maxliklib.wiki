## gumbel1.cpp

gumbel1.cpp finds the log likelihood component and associated gradient at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd1bv gumbel(double y,vec beta)

The struct fd1bv has double element value, vec element grad,  and bool element fin.  The log likelihood component is value, and the gradient is grad.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale1.cpp, and gumbel01.cpp are required.
