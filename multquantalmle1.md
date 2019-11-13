## multquantalmle1.cpp
multquantalmle1.cpp finds maximum-likelihood estimates for a model defined as in multquantallik1.cpp.  It uses the same external variables as multquantallik1.cpp.

The function declaration is

mlevar1 multquantalmle1(maxit,maxits,tol,start,stepmax,b)

Here mlevar1 is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function and the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;.

The arguments used are derived from gradascent.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses multquantallik1.cpp, gradascent.cpp, twopointg.cpp, multquantal1.cpp, cumloglog1.cpp, cumlogit1.cpp, cumprobit1.cpp, multlogit1.cpp,  davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.
