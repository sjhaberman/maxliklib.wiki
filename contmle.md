## contmle.cpp
contmle.cpp provides the maximum log likelihood, maximum likelihood estimate, and associated Hessian matrix for a model for *n* continous response variables *Y<sub>i</sub>*, *0&leq;i<n*, and corresponding 2 by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a continuous random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension 2.  The parameter definition is determined by the external char variable choice defined as in cont.cpp.  The other external variables are defined as in contlik.cpp.

The function declaration is

mlevarb contmle(maxit,maxits,tol,start,stepmax,b)

Here mlevar bis a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;, the *p* by *p* Hessian matrix of the log-likelihood function at mle, and the bool variable fin that is true if the log likelihood is defined at start and false otherwise.

The arguments used are derived from nrbv.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses cont.cpp, contlik.cpp, gumbel012.cpp, gumbel.cpp, locationscale.cpp, logistic012.cpp, logistic.cpp, normal012.cpp, normal.cpp, nrbv.cpp, nrbwv.cpp, newton.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.
