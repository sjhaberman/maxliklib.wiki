## quantalmle.cpp
quantalmle.cpp finds maximum-likelihood estimates for a model in which, for nonnegative  integers i<n, a response variable y<sub>i</sub> corresponds to a real parameter &lambda;<sub>i</sub>=&beta;'x<sub>i</sub>' for the *p*-dimensional predicting vector x<sub>i</sub> and the *p*-dimensional parameter vector &beta;.  Here &lambda;<sub>i</sub> is the parameter for a complementary log-log, logit, log-mean, or probit model.

The function declaration is

mlevar quantalmle(maxit,maxits,tol,start,stepmax,b)

Here mlevar is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;, and the *p* by *p* Hessian matrix of the log-likelihood function at mle.

The arguments used are derived from nrv.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses quantallik.cpp, nrv.cpp, quantal.cpp, cloglog.cpp, logit.cpp, logmean.cpp, probit.cpp, nrwv.cpp, newton.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  In addition, an external *n* by *p* matrix global_x, an external *n*-dimensional integer vector global_y, an external nonnegative external vector global_w, and an external char variable choice are required.  Row i of global_x is the transpose of x<sub>i</sub>, element i of global_y is y<sub>i</sub>, and element i of global_w is a weight attached to observation i.  In typical cases, weights represent frequency counts or are intended to function as if they were frequency counts. The rows of global_x that correspond to positive elements of w should span the space of *p*-dimensional vectors.  The exact condition for existence of the maximum-likelihood estimate are discussed in Chapter 8 of the 1974 book *The Analysis of Frequency Data* by S. J. Haberman.  A necessary and sufficient condition is that an *n*-dimensional vector z exist such that all elements of z are positive and less than 1 and global_x'global_y=global_x'z.  The variable choice is 'C' for complementary log-log, 'L' for logit, 'M' for log-linear, and 'P' for probit.
