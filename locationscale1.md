## locationscale1.cpp

locationscale1.cpp finds the log likelihood component and associated gradient at a real number *y* for a random variable with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is a standard density, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd1bv locationscale1(double y,vec beta,<fd1(double)> f)

Here f is log g and the corresponding first  derivative1. The struct fd1 has elements value and der1 that correspond respectively to the value and first derivative of the log density.  The struct fd1bv has double element value, vec element grad,  and bool element fin.  The log likelihood component is value, and the gradient is grad.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library is required.
