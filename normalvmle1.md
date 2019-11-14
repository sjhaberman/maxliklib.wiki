## normalvmle1.cpp
normalvmle1.cpp provides the maximum log likelihood and maximum likelihood estimate for a model for *n* continous response vectors Y<sub>i</sub>, *0&leq;i<n*, of finite and positive dimension *d* and corresponding *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of Y<sub>*i*</sub> given X<sub>*i*</sub> is that of a continuous random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension 2.  The parameter is defined as in normalv1.cpp.

The function declaration is

mlevar1b normalvmle1(maxit,maxits,tol,start,stepmax,b)

Here mlevar1b is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;, and the bool variable fin that is true if the log likelihood is defined at start and false otherwise.  The function normalvmle1.cpp requires the external array global_x with global_x[i] the *q* by *p* matrices X<sub>*i*</sub> for nonnegative integers *i<n*,  an external array global_y with global_y[i] equal Y<sub>i</sub> for nonnegative integers *i<n*, an external offset vector array global_offset wih global_offset[i] the offset vector o<sub>*i*</sub>, and a nonnegative weight vector global_w with global_w(i) the weight for Y<sub>i</sub> and X<sub>*i*</sub> for nonnegative integers *i<n*.  

The arguments used are derived from gradascentb.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses normalvlik1.cpp, normalv1.cpp, pack.cpp, unpack.cpp, gradascentb.cpp, twopointbg.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.
