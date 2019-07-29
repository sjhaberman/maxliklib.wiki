## hermpw.cpp
hermpw.cpp finds the quadrature points and quadrature weights for Gauss-Hermite quadrature.


The function declaration is

pw hermpw(int n)

The struct pw has vector elements points and weights.  The number of quadrature points is n.  The ordered quadrature points are in points.  The corresponding quadrature weights are in weights.  The function uses hermcoeff.cpp, hermpoly.cpp, and the Armadillo library.
