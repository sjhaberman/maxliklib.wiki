## unpack.cpp
unpack.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard distribution and for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd2bv cont(double y,vec beta)

The struct fd2bv has double element value, vec element grad, mat element hess, and bool element fin.  The log likelihood component is value, the gradient is grad, and the hessian is hess.  The value returned depends on the external char variable choice.  If choice='G', then *z* has a standard Gumbel distribution.  If choice='L', then *z* has a standard logistic distribution.  Otherwise *z* has a standard normal distribution.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, gumbel012.cpp, gumbel.cpp, locationscale.cpp,  logistic012.cpp, logistic.cpp, normal012.cpp, and normal.cpp are required.
