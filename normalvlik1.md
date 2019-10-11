## normalvlik1.cpp

normalvlik1.cpp provides the log likelihood and its gradient for a model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv1.cpp.

The function declaration is

fd1bv normalvlik1(vec beta)

fd1bv is a struct with elements the double precision number value, the *p*-dimensional vector grad,  and the bool variable fin with value true if the log likelihood is defined and false otherwise. The *p*-dimensional vector beta is the parameter vector &beta;. The function normalvlik requires the external array global_x with global_x[i] the *q* by *p* matrices X<sub>*i*</sub> for nonnegative integers *i<n*,  an external array global_y with global_y[i] equal Y<sub>i</sub> for nonnegative integers *i<n*, an external offset vector array global_offset wih global_offset[i] the offset vector o<sub>*i*</sub>, and a nonnegative weight vector global_w with global_w(i) the weight for Y<sub>i</sub> and X<sub>*i*</sub> for nonnegative integers *i<n*.  The parametrization of Y<sub>i</sub> is defined as in normalv.cpp.

The function normalvlik1.cpp uses the Armadillo library as well as normalv1.cpp, pack.cpp, and unpack.cpp.
