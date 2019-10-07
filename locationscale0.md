## locationscale0.cpp

locationscale0.cpp finds the log likelihood component  at a real number *y* for a random variable with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is a standard density, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd0bv locationscale0(double y,vec beta,<double(double)> f)

Here f is log g.   The struct fd0bv has double element value  and bool element fin.  The log likelihood component is value.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library is required.
