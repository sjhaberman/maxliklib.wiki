## gumbel.cpp

gumbel.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd2bv gumbel(double y,vec beta)

The struct fd2bv has double element value, vec element grad, mat element hess, and bool element fin.  The log likelihood component is value, the gradient is grad, and the hessian is hess.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale.cpp, and gumbel012.cpp are required.
