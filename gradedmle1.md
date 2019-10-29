## gradedmle1.cpp
gradedmle1.cpp provides the log maximum likelihood and maximum-likelihood estimate for a model for *n* nonnegative integer response variables *Y<sub>i</sub>*, *0&leq;i<n*, with values less than the positive integer *r<sub>i</sub>* and corresponding *r<sub>i</sub>-1* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a nonnegative integer random variable with values less than *r<sub>i</sub>* with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *r<sub>i</sub>-1*.  The parameter definition is determined by the external char variable choice as in gradedf1.cpp.  It must be the case that all parameter vectors have strictly increasing elements.

The function declaration is

mlevar1b gradedmle1(maxit,maxits,tol,start,stepmax,b)

Here mlevar1b is a struct object with elements the double-precision number maxloglik equal to the maximum of the log likelihood function, the *p*-dimensional vector mle equal to the maximum likelihood estimate of the slope vector &beta;, and the bool variable fin that is true if start is a permitted value of &beta; and false otherwise.

The arguments used are derived from twopointbg.cpp.  They are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.

The Armadillo library is used.  The algorithm uses gradedlik1.cpp, graded1.cpp, gradf1.cpp, gumbelf01.cpp, logisticf01.cpp, normalf01.cpp, gradascentb.cpp, twopointbg.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.
