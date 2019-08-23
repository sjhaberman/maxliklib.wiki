## locationscale.cpp
locationscale.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard  distribution and for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd2bv location(double y,vec beta,<fd2(double)> f)

Here f is the log density and corresponding first and second derivative for the random variable *z*. The struct fd2 has elements value, der1, and der2 that correspond respectively to the value, first derivative, and second derivative of the log density.  The struct fd2bv has double element value, vec element grad, mat element hess, and bool element fin.  The log likelihood component is value, the gadient is grad, and the hessian is hess.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library is required.
