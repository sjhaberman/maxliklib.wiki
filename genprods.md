## genprods.cpp
genprods.cpp generates a collection of quadrature points and quadrature weights for a multivariate integral from quadrature weights and quadrature points for a univariate integral.


The function declaration is

pws genprods(imat indices,pw pws [ ])

The struct pw has vector elements points and weights.  The vector points and the vector weights have the same number of elements.  Here points are quadraturepoint and weights are quadrature weights.  The struct pws has matrix elements points and vector elements weights.  Each column of points is a quadrature vector and each element of weights is a quadrature weight for a quadrature vector.  The columns of indices specify the quadrature vectors and quadrature weights to construct from pws.  If indices has *p* elements, then, for a column k of indices, the corresponding quadrature point is the tensor product of column *k(j)* of pws[k(j)].points for *0&le;j<p*, and the quadrature weight is the product of element *k(j)* of pws[k(j)].weights for *0&le;j<p*.  The Armadillo library is used.
