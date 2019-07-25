## quantallik.cpp
quantallik.cpp provides the log likelihood and its gradient and Hessian matrix for a model for integer response variables and predictor vectors for a model in which each response variable *Y* given a predictor vector *X* of dimension *p* is a Bernoulli or Poisson variable distributed as a random variable with an associated parameter &beta;'X for some vector &beta; of dimension *p*.  The parametrization is determined as in quantal.cpp by the external char variable choice.

The function declaration is

fd2v quantallik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The vector beta is the parameter vector &beta;. The function quantallik requires an external matrix global_x of dimension *n* by *p*, an external integer vector global_y of dimension *n*, a nonnegative weight vector w of dimension *n*, and an external char variable choice.  If choice is 'C', the parameterization is defined as in cloglog.cpp.  If choice is 'L', the parameteriation is defined as in logit.cpp.  If choice is 'N', the parameterization is defined as in probit.cpp.  If choice is 'P', the parameterization is defined as in logmean.cpp.

The function quantallik.cpp uses the Armadillo library as well as quantal.cpp, cloglog.cpp, logit.cpp, logmean.cpp, and probit.cpp.
