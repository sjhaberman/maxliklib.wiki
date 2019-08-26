## normal.cpp
normal.cpp fd2 finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* for a random variable distributed as &phi;(&beta;(0)+&beta;(1)*y*)&beta;(1), where &phi; is the standard normal density, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd2bv normal(double y,vec beta)

The struct fd2bv has double element value, vec element grad, mat element hess, and bool element fin.  The log likelihood component is value, the gradient is grad, and the Hessian is hess.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale.cpp, and normal012.cpp are required.
