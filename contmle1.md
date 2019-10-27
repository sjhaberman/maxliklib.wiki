## contmle1.cpp
contmle1.cpp provides the maximum log likelihood and maximum likelihood estimate for a model for *n* continous response variables *Y<sub>i</sub>*, *0&leq;i<n*, and corresponding 2 by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a continuous random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension 2.  The parameter definition is determined by the external char variable choice defined as in cont1.cpp.  The other external variables are defined as in contlik1.cpp.

The function declaration is

mlevar1b contmle1(maxit,maxits,tol,start,stepmax,b)

Here mlevar1b is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function and the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;, and the bool variable fin that is true if the log likelihood is defined at start and false otherwise.

The arguments used are derived from gradascentb.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses cont1.cpp, contlik1.cpp, gumbel01.cpp, gumbel1.cpp, locationscale1.cpp, logistic01.cpp, logistic1.cpp, normal01.cpp, normal1.cpp, gradascentb.cpp, twopointbg.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.
