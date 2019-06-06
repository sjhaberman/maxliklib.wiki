## logits.cpp
logits.cpp performs a logit analysis.

The function declaration is

mlevar logits(maxit,maxits,tol,start,stepmax,b)

Here mlevar is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector beta, and the *p* by *p* estimated asymptotic covariance matrix associated with mle.

The arguments used are derived from nrv.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  With logits.cpp, logitfunct.cpp, wcrossprod.cpp, and nrv.cpp must be used.  In addition, the function requires an external struct xyz of typeThe function logitfunct requires an external struct xyz of type regvars with elements the *n* by *p* matrix x, the *n*-dimensional vector y, and the *n*-dimensional vector weight.  This struct must be defined by another c++ function.  The *n*-dimensional vector of logits is x\*beta.  The vector weight provides observation weights.  The matrix x should have rank *p*, and the elements of weight should be nonnegative.  In typical cases, they represent frequency counts or are intended to function as if they were frequency counts.

                )
