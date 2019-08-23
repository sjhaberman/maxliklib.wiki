## logistic.cpp
logistic.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard logistic distribution and for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd2bv logistic(double y,vec beta)

The struct fd2bv has double element value, vec element grad, mat element hess, and bool element fin.  The log likelihood component is value, the gadient is grad, and the hessian is hess.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale.cpp, and logistic012.cpp are required.
