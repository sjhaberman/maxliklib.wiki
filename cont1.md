## cont1.cpp

cont1.cpp finds the log likelihood component and associated gradient at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard distribution and for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd1bv cont(double y,vec beta)

The struct fd1bv has double element value, vec element grad, and bool element fin.  The log likelihood component is value, and the gradient is grad.  The value returned depends on the external char variable choice.  If choice='G', then *z* has a standard Gumbel distribution.  If choice='L', then *z* has a standard logistic distribution.  Otherwise *z* has a standard normal distribution.  The variable fin is true if element &beta;(1) is positive and false otherwise.  The Armadillo library, gumbel01.cpp, gumbel1.cpp, locationscale1.cpp,  logistic01.cpp, logistic1.cpp, normal01.cpp, and normal1.cpp are required.
