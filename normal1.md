## normal1.cpp

normal1.cpp  finds the log likelihood component and associated gradient  at a real number *y* for a random variable distributed as &phi;(&beta;(0)+&beta;(1)*y*)&beta;(1), where &phi; is the standard normal density, for a parameter vector &beta; of dimension 2.  The component &beta;(1) should be positive.


The function declaration is

fd1bv normal012(double y,vec beta)

The struct fd1bv has double element value, vec element grad,  and bool element fin.  The log likelihood component is value, and the gradient is grad.  The variable fin is true if element beta(1) is positive and false otherwise.  The Armadillo library, locationscale1.cpp, and normal01.cpp are required.
