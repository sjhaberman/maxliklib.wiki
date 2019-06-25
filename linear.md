## linear.cpp
linear.cpp provides an approximation to the location of the maximum of a differentiable real function on the real function based on linear interpolation of the derivative values at two distinct points.

The function declaration is

double linear(double x0,double x1,double g0,double g1)

The function arguments are the two points x0 and x1, the derivative g0 at x0, and the derivative g1 at x1. The values of g0 and g1 must differ.  The estimated location x0-(x1-x0)g0/(g1-g0) of the maximum is returned.
