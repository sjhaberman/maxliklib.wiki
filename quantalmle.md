## quantalmle.cpp
quantalmle.cpp finds maximum-likelihood estimates for a model and external variables defined as in quantallik.cpp.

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

The Armadillo library is used.  The algorithm uses quantallik.cpp, nrv.cpp, quantal.cpp, cloglog.cpp, logit.cpp, logmean.cpp, probit.cpp, nrwv.cpp, newton.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp. Necessary and sufficient conditions for existence of the maximum-likelihood estimate are discussed in Chapter 8 of the 1974 book *The Analysis of Frequency Data* by S. J. Haberman.
