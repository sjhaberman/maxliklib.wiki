## normalv1.cpp
normalv1.cpp finds the log likelihood component and associated gradient  at a vector y of positive and finite dimension *d* for a random vector distributed as v+Az for a vector v of dimension *d*, a lower-triangular *d* by *d* matrix A, and random vector z with a standard multivariate normal distribution, so that the expectation of z is the vector of dimension *d* with all elements 0 and the covariance matrix of z is the *d* by *d* identity matrix. Corresponding to the vector v and the matrix A is a parameter vector &beta; of dimension *d(d+3)/2*.  The inital *d* elements of &beta; are the elements of v, and, for nonnegative integers *i* and *j* such that *j&le; i&le; d-1*,  &beta;(*k*) is row *i* and column *j* of A if *k=d+j+i(i+1)/2*.


The function declaration is

fd1bv normalv1(vec y,vec beta)

The struct fd1bv has double element value, vec element grad,  and bool element fin.  The log likelihood component is value, and the gradient is grad. The variable fin is true if element &beta;(k) is positive for *k=d+i(i+3)/2* for a nonnegative integer *i<d* and false otherwise.  The Armadillo library, pack.cpp, and  unpack.cpp are required.
