## probits.cpp
probits.cpp performs a probit analysis.

The function declaration is

mlevar probits(maxit,maxits,tol,start,stepmax,b)

Here mlevar is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector beta, and the *p* by *p* estimated asymptotic covariance matrix associated with mle.

The arguments used are derived from nrv.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  With probits.cpp, probitfunct.cpp, wcrossprod.cpp, and nrv.cpp must be used.  In addition, the function requires an external struct xyw of type regvars with elements the *n* by *p* matrix x of predicting variables, the *n*-dimensional vector y of response variables with values at least 0 and no greater than 1, and the *n*-dimensional vector weight w.  This struct must be defined by another c++ function.  The *n*-dimensional vector of probits is x\*beta.  The vector weight provides nonnegative observation weights.  In typical cases, they represent frequency counts or are intended to function as if they were frequency counts. The rows of x that correspond to positive elements of w should span the space of *p*-dimensional vectors.  The exact condition for existence of the maximum-likelihood estimate are discussed in Chapter 8 of the 1974 book *The Analysis of Frequency Data* by S. J. Haberman.  A necessary and sufficient condition is that an *n*-dimensional vector z exist such that all elements of z are positive and less than 1 and x'y=x'z.
