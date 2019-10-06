## cont0.cpp

cont0.cpp finds the log likelihood component at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard distribution and for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd0bv cont(double y,vec beta)

The struct fd0bv has double element value and bool element fin.  The log likelihood component is value.  The value returned depends on the external char variable choice.  If choice='G', then *z* has a standard Gumbel distribution.  If choice='L', then *z* has a standard logistic distribution.  Otherwise *z* has a standard normal distribution.  The variable fin is true if element &beta;(1) is positive and false otherwise.  The Armadillo library, gumbel00.cpp, gumbel0.cpp, locationscale0.cpp,  logistic00.cpp, logistic0.cpp, normal00.cpp, and normal0.cpp are required.
