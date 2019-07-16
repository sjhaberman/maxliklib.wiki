Welcome to the maxliklib wiki!
# Maxliklib: C++ functions for use in maximum likelihood
Maxliklib provides a library of C++ functions for use in maximum likelihood.  The library builds on the Armadillo library found at http://arma.sourceforge.net.  The Armadillo library is described in a paper, " Armadillo: a template-based C++ library for linear algebra,"  by Conrad Sanderson and Ryan Curtis in 2016 in the _Journal of Open Source Software_, 1, 26.  https://doi.org/10.1007/978-3-319-96418-8_50.  All numerical variables in maxliklib have type int or double.  Compilation flags depend on the specific operating system, C++ compiler, and location of the Armadillo installation.  When a function has a line "#include<armadillo\>," then compiling and linking requires use of the Armadillo library.

### Functions related to the Newton-Raphson algorithm
These functions are in the repository directory **Newton-Raphson**.  They include the following:
* newton.cpp is a single step in the Newton-Raphson algorithm for maximization of a real function on the real line when the second derivative of the function is always negative.
* newtons.cpp is a single step in the Newton-Raphson algorithm for maximization of a real function on the real line.  The Newton-Raphson step is used for a negative second derivative.  Otherwise, a step for gradient ascent is used.
* nr.cpp is a Newton-Raphson algorithm for maximization of a real function f.value on the real line with a continuous and negative second derivative such that f.value(x) approaches -&infin; as |x| approaches &infin;.  Some modifications of the algorithm are made to ensure stability.
* nrs.cpp is similar to nr.cpp; however, it is not required that the second continuous derivative be negative.  It still is required that a single critical point exists and f.value(x) approaches -&infin; as |x| approaches &infin;.  Some modifications of the Newton-Raphson algorithm are made to ensure stability.
* nrv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin;.  Modifications of the Newton-Raphson algorithm are used to ensure stability.
* nrvs.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin; and such that f.value has only one critical point.  Modifications of the Newton-Raphson algorithm are used to ensure stability.
* nrwv.cpp is a modified Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space under the conditions of nrv.cpp.  The algorithm is concerned with maximization of f.value(x+av) over real a for *p*-dimensional vectors x and v such that f.value(x+av) is strictly increasing at a=0.  The approach is closely related to that in nr.cpp.
* nrswv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space under the conditions of nrvs.cpp.  The algorithm is concerned with maximization of f.value(x+av) over real a for *p*-dimensional vectors x and v such that f.value(x+av) is strictly increasing at a=0.  The algorithm corresponds to gradient descent if the Hessian matrix of f.value at x is not negative-definite.

### Functions based on interpolation for two points

These functions are in the directory twopoints.

* davidon.cpp approximates the location of the maximum of a real function  on the real line by use of a cubic interpolation based on the value and derivative of the real function  at two distinct points.
* linear.cpp approximates the location of the maximum of a real function on the real line by use of a linear interpolation based on the derivative of the real function at two different points.
* twopoint.cpp finds the location and value of the maximum of a real function on the real line that approaches -&infin; as the absolute value of the argument approaches &infin;.  The function only requires the function and its derivatives, although it is best used with functions that are thrice continuously differentiable.  The function is based on the cubic interpolation in davidon.cpp.
* twopointg.cpp is a variation of twopoint.cpp used in multi-dimensional cases in maximization along a line.

### Gradient ascent

In the directory **gradascent** is the following function for gradient ascent.
* gradascent.cpp.

### Utility functions

These functions are in the directory **tools**.
* modit.cpp is used to limit steps in algorithms.
* rebound.cpp is used to update bounds on the location of a maximum.


### Functions for maximization of the log likelihood for response variables with nonnegative integer values.
These functions are in the repository directory **quantal**.  They all use the Newton-Raphson algorithm with modifications as in nrv.cpp.
* cloglog.cpp finds the log likelihood component and associated first and second derivatives for a Bernoulli variable with probability p=1-exp(-exp(&beta;)) of a value 1 for some real &beta;.
* logit.cpp finds the log likelihood component and associated first and second derivatives for a Bernoulli variable with probability p=1/(1+exp(-&beta;)) of a value 1 for some real &beta;.
* probit.cpp finds the log likelihood component and associated first and second derivatives for a Bernoulli variable with probability p=&Phi;(&beta;)  of a value 1 for some real &beta;, where &Phi; is the standard normal cumulative distribution function.
* logmean.cpp finds the log likelihood component and associated first and second derivatives for a Poisson variable with mean exp(&beta;) for some real &beta;.
* quantal.cpp finds the log likelihood component and associated first and second derivatives for a variable with one of the distributions specified by cloglog.cpp, logit.cpp, probit.cpp, and logmean.cpp.
* quantallik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which each response variable given a predictor vector is a Bernoulli or Poisson variable with an associated parameter that is a linear function of the predictor.  This function applies to complementary log-log, logit, probit, and log-linear models.
* quantalmle.cpp finds the maximum log likelihood, maximum-likelihood estimate, and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a model with log likelihood defined as in quantallik.cpp.
* cumloglog.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable on the nonnegative integer less than *r*, with conditional probability of response *y=i+1* given *y>=i* equal to 1-exp(-exp(&beta;(i))) for *i<r-1* for an *r-1*-dinensional vector &beta;.
* cumlogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable on the nonnegative integer less than *r*, with conditional probability of response *y=i+1* given *y>=i* equal to 1/(1+exp(-&beta;(i))) for *i<r-1* for an *r-1*-dinensional vector &beta;.
* cumprobit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable on the nonnegative integer less than *r*, with conditional probability of response *y=i+1* given *y>=i* equal to &Phi;(&beta;(i)) for *i<r-1* for an *r-1*-dinensional vector &beta;.
* multlogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable on the nonnegative integer less than *r*, with probability of response y proportional to exp(&beta;(y)) for a nonnegative integer response *y<r* and an *r*-dinensional vector &beta;.
* multquantal.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable with a parameter specified  by cumloglog.cpp, cumlogit.cpp, cumprobit.cpp, or multlogit.cpp.
* multquantallik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which each response variable given a predictor vector has a polytomous distribution with a parameter that is a linear function of the predictor.  This function applies to parameters specified by multquantal.cpp.
* multquantalmle.cpp finds the maximum log likelihood, maximum-likelihood estimate, and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a log-likelihood defined as in multquantallik.cpp.
