## davidon.cpp
davidon.cpp provides an approximation to the location of the maximum of a differentiable real function on the real function based on cubic interpolation of the function and derivative values at two distinct points.

The function declaration is

double davidon(double x0,double x1,double f0,double f1,double g0,double g1)

The function arguments are the two points x0 and x1, the function value f0 at x0, the function value f1 at x1, the derivative g0 at x0, and the derivative g1 at x1. Use of davidon.cpp requires linear.cpp but not Armadillo.  Linear interpolation based on g0 and g1 is used if the cubic interpolation is not feasible.  If neither interpolation is feasible, then the midpoint of x0 and x1 is returned.
