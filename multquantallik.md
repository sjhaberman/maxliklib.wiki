## quantallik.cpp
quantallik.cpp provides the log likelihood and its gradient and Hessian matrix for a model for integer response variables and predictor vectors.

The function declaration is

fd2v quantallik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The vector beta is the parameter vector &beta;. The function quantallik requires an external matrix global_x of dimension *n* by *p*, an external integer vector y of dimension *n*, a nonnegative weight vector w of dimension *n*, and an external char variable choice with possible values 'C' (complementary log-log), 'L' (logit), 'P' (probit), and 'M' (log-linear).  These variables must be defined by another c++ function.  The *n*-dimensional vector of observation parameters is x\*beta.  The vector weight provides observation weights.  The rows of x that correspond to positive elements of weight should span a space of dimension *p*.  In typical cases, they represent frequency counts or are intended to function as if they were frequency counts.  The elements of y are integer responses 0.

The function quantallik.cpp uses the Armadillo library as well as quantal.cpp, cloglog.cpp, logit.cpp, logmean.cpp, and probit.cpp.
