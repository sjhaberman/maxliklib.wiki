## adaptv.cpp
adaptv.cpp provides a linear transformation of a set of vector quadrature points and adjusts the correponding weights for each point.  The linear transformation has the form L(x)=a+Bx for the vector x, where  a is a vector with the same dimension as x and B is a lower triangular matrix with the number of rows and the number of columns equal to the dimension of x.  The linear transformation is applied to each quadrature point and the weights are multiplied by the determinant of B.


The function declaration is

pwv adapt(vec loc, mat lt, pwv pws)

The struct pwv has matrix element points and vector element weights.  The variable loc is a and the variable lt is B.  The original points are provided by pws.points, and the original weights are pws.weights.  The transformed points are adaptv.points, and the transformed weights are adaptv.weights.  If any diagonal element of lt is not positive, then adaptv is set equal to pws.  The Armadillo library is used.
