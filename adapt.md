## adapt.cpp
adapt.cpp provides a linear transformation of a set of real quadrature points and adjusts the correponding weights for each point.  The linear transformation has the form *L(x)=a+bx* for *x* real, where *a* a  real number and *b* is a positive real number.  The linear transformation is applied to each quadrature point and the weights are multiplied by *b*.


The function declaration is

pw adapt(double loc, double scale, pw pws)

The struct pw has vector elements points and weights.  The variable loc is *a* and the variable scale is *b*.  The original points are provided by pws.points, and the original weights are pws.weights.  The transformed points are adapt.points, and the transformed weights are adapt.weights.  If scale is not positive, then adapt is set equal to pws.  The Armadillo library is used.
