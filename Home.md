Welcome to the maxliklib wiki!
# Maxliklib: C++ functions for use in maximum likelihood

Maxliklib provides a library of C++ functions for use in maximum likelihood.  The library builds on the Armadillo library found at http://arma.sourceforge.net.  The Armadillo library is described in a paper, " Armadillo: a template-based C++ library for linear algebra,"  by Conrad Sanderson and Ryan Curtis in 2016 in the _Journal of Open Source Software_, 1, 26.  https://doi.org/10.1007/978-3-319-96418-8_50.  All numerical variables in maxliklib have type int or double.  Compilation flags depend on the specific operating system, C++ compiler, and location of the Armadillo installation.  When a function has a line "#include<armadillo\>," then compiling and linking requires use of the Armadillo library.

### Functions related to the Newton-Raphson algorithm

These functions are in the repository directory **Newton-Raphson**.  They include the following:

* newton.cpp is a single step in the Newton-Raphson algorithm for maximization of a real function on the real line when the second derivative of the function is always negative.

* newtons.cpp is a single step in the Newton-Raphson algorithm for maximization of a real function on the real line.  The Newton-Raphson step is used for a negative second derivative.  Otherwise, a step for gradient ascent is used.

* nr.cpp is a Newton-Raphson algorithm for maximization of a real function f.value on the real line with a continuous and negative second derivative such that f.value(*x*) approaches -&infin; as *|x|* approaches &infin;.  Some modifications of the algorithm are made to ensure stability.

* nrb.cpp is a Newton-Raphson algorithm for maximization of a real function f.value on an open nonempty real interval with a continuous and negative second derivative such that f.value(*x*) approaches -&infin; as *x* approaches the upper or lower interval bound.  Some modifications of the algorithm are made to ensure stability and to ensure that iterations remain within the interval.

* nrs.cpp is similar to nr.cpp; however, it is not required that the second continuous derivative be negative.  It still is required that a single critical point exists and f.value(*x*) approaches -&infin; as *|x|* approaches &infin;.  Some modifications of the Newton-Raphson algorithm are made to ensure stability.

* nrbs.cpp is similar to nrs.cpp; however, the function is defined on a nonempty open real interval and f.value(*x*) approaches -&infin; as *x* approaches the upper or lower interval bound.  In addition to modifications of the Newton-Raphson algorithm in nrs.cpp, further modifications are made to ensure that iterations remain within the interval.

* nrv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin;.  The Hessian matrix of f.value is assumed negative definite.  Modifications of the Newton-Raphson algorithm are used to ensure stability.

* nrbv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a nonempty open convex subset of a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin; or as x approaches the boundary of the set.  The Hessian matrix of f.value is assumed negative definite.  Modifications of the Newton-Raphson algorithm are used to ensure stability.

* nrvs.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin; and such that f.value has only one critical point. It is assumed that f.value also has only one critical point on lines within the *p*-dimensional vector space. Modifications of the Newton-Raphson algorithm are used to ensure stability.

* nrbvs.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a nonempty convex subsest of a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin; or as x approaches the set boundary and such that f.value has only one critical point. It is assumed that f.value also has only one critical point on intersections of lines within the vector space and the convex set. Modifications of the Newton-Raphson algorithm are used to ensure stability.

* nrwv.cpp is a modified Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space under the conditions of nrv.cpp.  The algorithm is concerned with maximization of f.value(x+<i>a</i>v) over real *a* for *p*-dimensional vectors x and v such that f.value(x+<i>a</i>v) is strictly increasing at *a=0*.  The approach is closely related to that in nr.cpp.

* nrbwv.cpp is a modified Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a nonempty open subset of a *p*-dimensional vector space under the conditions of nrbv.cpp.  The algorithm is concerned with maximization of f.value(x+<i>a</i>v) over real *a* for *p*-dimensional vectors x and v such that f.value(x+<i>a</i>v) is strictly increasing at *a=0*.  The approach is closely related to that in nrb.cpp.

* nrswv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space under the conditions of nrvs.cpp.  The algorithm is concerned with maximization of f.value(x+<i>a</i>v) over real *a* for *p*-dimensional vectors x and v such that f.value(x+<i>a</i>v) is strictly increasing at *a=0*.  The algorithm corresponds to gradient descent if the Hessian matrix of f.value at x is not negative-definite.

* nrbswv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a nonempty open convex subset of *p*-dimensional vector space under the conditions of nrbvs.cpp.  The algorithm is concerned with maximization of f.value(x+<i>a</i>v) over real *a* for *p*-dimensional vectors x and v such that f.value(x+<i>a</i>v) is strictly increasing at *a=0*.  The algorithm corresponds to gradient descent if the Hessian matrix of f.value at x is not negative-definite.

### Functions based on interpolation for two points

These functions are in the directory twopoints.

* davidon.cpp approximates the location of the maximum of a real function  on the real line by use of a cubic interpolation based on the value and derivative of the real function  at two distinct points.  The approach is closely related to the technical report of W. C. Davidon in 1959 with digital object identifier 10.2172/4252678 and Argonne National Laboratory code ANL-5990.

* linear.cpp approximates the location of the maximum of a real function on the real line by use of a linear interpolation based on the derivative of the real function at two different points.

* twopoint.cpp finds the location and value of the maximum of a real function on the real line that approaches -&infin; as the absolute value of the argument approaches &infin;.  The function only requires the function and its derivatives, although it is best used with functions that are thrice continuously differentiable.  The function is based on the cubic interpolation in davidon.cpp.

* twopointb.cpp finds the location and value of the maximum of a real function on a nonempty open real interval that approaches -&infin; as the argument approaches the upper or lower bound of the interval.  The function only requires the function and its derivatives, although it is best used with functions that are thrice continuously differentiable.  The function is based on the cubic interpolation in davidon.cpp.

* twopointg.cpp is a variation of twopoint.cpp used in multi-dimensional cases in maximization along a line with a vector space of finite dimension.

* twopointbg.cpp is a variation of twopointg.cpp used in multi-dimensional cases in maximization along a line for a function on a nonempty open convex set within a vector space of finite dimension.


### Gradient ascent

In the directory **gradascent** are the following functions for gradient ascent.

* gradascent.cpp is for a real function on a finite-dimensional vector space that are at least continuously differentiable, although the algorithm is best-behaved if the function is thrice continuously differentiable.  The function should approach -&infin; when the norm of the function argument approaches &infin;, the function should have a unique critical point, and the function should have a unique critical point along each line.

* gradascentb.cpp is for a real function on an open convex subset of a finite-dimensional vector space that are at least continuously differentiable, although the algorithm is best-behaved if the function is thrice continuously differentiable.   The function should approach -&infin; whenever the norm of the function argument approaches &infin; or the function argument approaches a boundary point of the convex set, the function should have a unique critical point, and the function should have a unique critical point along each line.

### Cyclic ascent

In the directory cyclic are the following functions used for cyclic ascent.

* cyclic.cpp is for a real function on a *p*-dimensional vector space that has a continuous and negative-definite Hessian matrix and achieves its maximum.

* nrcv.cpp is a modified Newton-Raphson algorithm for maximization of a real function defined as in cyclic.cpp subject to the constraint that, for a starting vector x and a nonnegative integer *j* less than *p*, the only vectors y considered are those in which the only element of y and x that differ is element *j*.

### Utility functions

These functions are in the directory **tools**.

* lw.cpp finds the probability mass function of the sum of mutually independent Bernoulli random variables by use of the algorithm of Frederic Lord and Marilyn Wingersky.

* lwm.cpp finds the probability mass function of the sum of mutually independent nonnegative random variables with a finite number of integer values by use of the algorithm of David Thissen, Mary Pommerich, Kathleen Billeaud, and Valerie S. L. Williams. 

* modit.cpp is used to limit steps in algorithms.

* rebound.cpp is used to update bounds on the location of a maximum.

### Functions related to quadrature

These functions related to Hermite polynomials are all based on the weight function equal to the normal density function.

* hermcoeff.cpp is used to compute the coefficient of a Hermite polynomial of a given order.

* hermpoly.cpp is used to compute the value of a Hermite polynomial of a given order at a specific real value.

* hermpw.cpp is used to compute the points and weights for Gauss-Hermite quadrature.

These functions are related to adaptive quadrature.

* adapt.cpp is used to perform a linear transformation on a set of quadrature points for numerical integration of a real function on the real line and to adjust the corresponding weight function.

* adaptv.cpp is used to perform a linear transformation on a set of quadrature points for numerical integration of a real function on a vector space and to adjust the corresponding weight function.

* gradfact.cpp enumerates all combinations of specified finite sets of integers;

* gradprods.cpp finds quadrature weights and quadrature points for multivariate integration based on quadrature weights and quadrature points for univariate integration.

### Functions for maximization of the log likelihood for response variables with nonnegative integer values.
These functions are in the repository directory **quantal**.  They all use the Newton-Raphson algorithm with modifications as in nrv.cpp.

* cloglog.cpp finds the log likelihood component and associated first and second derivatives for the complementary log-log parameterization such that &beta; is the real number for which 1-exp[-exp(&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.

* cloglog1.cpp finds the log likelihood component and associated first derivative for the complementary log-log parameterization such that &beta; is the real number for which 1-exp[-exp(&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.

* cloglog0.cpp finds the log likelihood component for the complementary log-log parameterization such that &beta; is the real number for which 1-exp[-exp(&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.

* logit.cpp finds the log likelihood component and associated first and second derivatives for the logit parameterization such that &beta; is the real number for which 1/[1+exp(-&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.

* logit1.cpp finds the log likelihood component and associated first  derivative for the logit parameterization such that &beta; is the real number for which 1/[1+exp(-&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.

* logit0.cpp finds the log likelihood component  for the logit parameterization such that &beta; is the real number for which 1/[1+exp(-&beta;)] is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.


* probit.cpp finds the log likelihood component and associated first and second derivatives for the probit parameterization such that &beta; is the real number  for which &Phi;(&beta;) is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.  Here &Phi; is the standard normal cumulative distribution function.

* probit1.cpp finds the log likelihood component and associated first derivative for the probit parameterization such that &beta; is the real number  for which &Phi;(&beta;) is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.  Here &Phi; is the standard normal cumulative distribution function.

* probit0.cpp finds the log likelihood component  for the probit parameterization such that &beta; is the real number  for which &Phi;(&beta;) is the positive probability *P(Y=1)<1* that a Bernoulli variable *Y* is equal to 1.  Here &Phi; is the standard normal cumulative distribution function.


* logmean.cpp finds the log likelihood component and associated first and second derivatives for the log-linear parameterization such that &beta; is the real number for which exp(&beta;) is the positive mean of a Poisson random variable *Y*.

* logmean1.cpp finds the log likelihood component and associated first derivative for the log-linear parameterization such that &beta; is the real number for which exp(&beta;) is the positive mean of a Poisson random variable *Y*.

* logmean0.cpp finds the log likelihood component a for the log-linear parameterization such that &beta; is the real number for which exp(&beta;) is the positive mean of a Poisson random variable *Y*.

* quantal.cpp finds the log likelihood component and associated first and second derivatives for the parameterization such that &beta; is the real number defined as in  cloglog.cpp, logit.cpp, probit.cpp, and logmean.cpp.  The external char variable choice specifies which parametrization is used.

* quantal1.cpp finds the log likelihood component and associated first derivative for the parameterization such that &beta; is the real number defined as in  cloglog1.cpp, logit1.cpp, probit1.cpp, and logmean1.cpp.  The external char variable choice specifies which parametrization is used.

* quantal0.cpp finds the log likelihood component for the parameterization such that &beta; is the real number defined as in  cloglog0.cpp, logit0.cpp, probit0.cpp, and logmean0.cpp.  The external char variable choice specifies which parametrization is used.


* quantallik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which each response variable *Y* given a predictor vector *X* of dimension *p* is a Bernoulli or Poisson variable distributed as a random variable with an associated parameter *o*+&beta;'X for some unknown vector &beta; of dimension *p* and some known real number *o*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in quantal.cpp.

* quantallik1.cpp finds the log likelihood and associated gradient for a model in which each response variable *Y* given a predictor vector *X* of dimension *p* is a Bernoulli or Poisson variable distributed as a random variable with an associated parameter *o*+&beta;'X for some unknown vector &beta; of dimension *p* and some known real number *o*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in quantal1.cpp.

* quantallik0.cpp finds the log likelihood  for a model in which each response variable *Y* given a predictor vector *X* of dimension *p* is a Bernoulli or Poisson variable distributed as a random variable with an associated parameter *o*+&beta;'X for some unknown vector &beta; of dimension *p* and some known real number *o*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in quantal0.cpp.

* quantalmle.cpp finds the maximum log likelihood, maximum-likelihood estimate, and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a model with parametrization defined as in quantallik.cpp.

* cumloglog.cpp finds the log likelihood component and associated gradient and Hessian matrix for the cumulative complementary log-log parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1-exp[-exp(&beta;<sub>*y*</sub>)]=*P(Y&geq; y+1)/P(Y&geq;y)*.


* cumloglog1.cpp finds the log likelihood component and associated gradient  for the cumulative complementary log-log parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1-exp[-exp(&beta;<sub>*y*</sub>)]=*P(Y&geq; y+1)/P(Y&geq;y)*.

* cumloglog0.cpp finds the log likelihood component   for the cumulative complementary log-log parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1-exp[-exp(&beta;<sub>*y*</sub>)]=*P(Y&geq; y+1)/P(Y&geq;y)*.

* cumlogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for the cumulative logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1/[1+exp(-&beta;<sub>*y*</sub>)] = *P(Y&geq; y+1)/P(Y&geq;y)*.


* cumlogit1.cpp finds the log likelihood component and associated gradient for the cumulative logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1/[1+exp(-&beta;<sub>*y*</sub>)] = *P(Y&geq; y+1)/P(Y&geq;y)*.

* cumlogit0.cpp finds the log likelihood component for the cumulative logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, 1/[1+exp(-&beta;<sub>*y*</sub>)] = *P(Y&geq; y+1)/P(Y&geq;y)*.

* cumprobit.cpp finds the log likelihood component and associated gradient and Hessian matrix for the cumulative probit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, &Phi; is the cumulative distribution function of a standard normal random variable, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, &Phi;(&beta;<sub>*y*</sub>) = *P(Y&geq; y+1)/P(Y&geq;y)*.

* cumprobit1.cpp finds the log likelihood component and associated gradient for the cumulative probit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, &Phi; is the cumulative distribution function of a standard normal random variable, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, &Phi;(&beta;<sub>*y*</sub>) = *P(Y&geq; y+1)/P(Y&geq;y)*.

* cumprobit0.cpp finds the log likelihood component for the cumulative probit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, *Y=y* with positive probability *P(Y=y)* for all nonnegative  integers *y<r*, *P(Y&geq;y)* is the probability that *Y&geq;y*, &Phi; is the cumulative distribution function of a standard normal random variable, and &beta; is the vector of dimension *r-1* such that, for all nonnegative integers *y<r-1*, &Phi;(&beta;<sub>*y*</sub>) = *P(Y&geq; y+1)/P(Y&geq;y)*.


* multlogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for the multinomial logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, for a nonnegative integers *y* less than *r*, the probability *P(Y=y)* is positive that *Y=y*, and &beta; is the vector of dimension *r-* such that exp(&beta;<sub>*y*</sub>) is *P(Y=y+1)/P(Y=0)* for each nonnegative integer *y<r-1*.

* multlogit1.cpp finds the log likelihood component and associated gradient  for the multinomial logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, for a nonnegative integers *y* less than *r*, the probability *P(Y=y)* is positive that *Y=y*, and &beta; is the vector of dimension *r-* such that exp(&beta;<sub>*y*</sub>) is *P(Y=y+1)/P(Y=0)* for each nonnegative integer *y<r-1*.

* multlogit0.cpp finds the log likelihood component  for the multinomial logit parameterization in which, for an integer *r>1*, *Y* is a nonnegative random variable with integer values less than *r*, for a nonnegative integers *y* less than *r*, the probability *P(Y=y)* is positive that *Y=y*, and &beta; is the vector of dimension *r-* such that exp(&beta;<sub>*y*</sub>) is *P(Y=y+1)/P(Y=0)* for each nonnegative integer *y<r-1*.


* multquantal.cpp finds the log likelihood component and associated gradient and Hessian matrix for a polytomous random variable with a parameterization specified  by cumloglog.cpp, cumlogit.cpp, cumprobit.cpp, or multlogit.cpp.  The external char variable choice  determines which parameterization is used.

* multquantal1.cpp finds the log likelihood component and associated gradient  for a polytomous random variable with a parameterization specified  by cumloglog1.cpp, cumlogit1.cpp, cumprobit1.cpp, or multlogit1.cpp.  The external char variable choice  determines which parameterization is used.

* multquantal0.cpp finds the log likelihood componentfor a polytomous random variable with a parameterization specified  by cumloglog0.cpp, cumlogit0.cpp, cumprobit0.cpp, or multlogit0.cpp.  The external char variable choice  determines which parameterization is used.


* multquantallik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in multquantal.cpp.

* multquantallik1.cpp finds the log likelihood and associated gradient for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in multquantal1.cpp.

* multquantallik0.cpp finds the log likelihood  for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in  multquantal0.cpp.


* multquantalmle.cpp finds the maximum log likelihood and associated maximum-likelihood estimate and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in multquantal.cpp.

* multquantalmle1.cpp finds the log likelihood and associated maximum-likelihood estimates for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  For each observation, the external char array choices defines the external char variable choice that determines the parametrization defined in multquantal1.cpp.



* ranklogit.cpp finds the log likelihood component and associated gradient and Hessian matrix for a random vector Y of dimension *r*, *r>1*, on the set &Pi;(*r*) of *r*-dimensional vectors y with distinct nonnegative integer elements no greater than *r-1*.  The model here is an alternative parametrization of a model described in a paper by H. Stern in 1990 in *The Journal of the American Statistical Association*, volume 85, pages 558-564.  The digital object identifier is 10.2307/2289798.  The parameter vector &beta; has dimension *r-1*.  The vector Y has elements *Y<sub>i</sub>* for nonnegative integers less than *r*. The probability *P(Y<sub>0</sub>=y)* that *Y<sub>0</sub>=y* is positive for nonnegative integers *y<r*, and exp(&beta;<sub>*y*</sub>)=*P(Y<sub>0</sub>=y+1)/P(Y<sub>0</sub>=0)* for nonnegative integers *y<r-1*. If *i* is a positive integer less than *r-2*, let *y<sub>h</sub>*, *0&leq; h<i*, be distinct nonnegative integers less than *r*, and let <i>y</i> and <i>z</i> be distinct nonnegative integers less than <i>r</i> that are unequal to any of the <i>y<sub>h</sub></i>. Then  <i>P(Y<sub>0</sub>=y)/P(Y<sub>0</sub>=z)</i> is the ratio of the probability that <i>Y<sub>i</sub>=y</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i> and the probability that <i>Y<sub>i</sub>=z</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i>.

* ranklogit1.cpp finds the log likelihood component and associated gradient  for a random vector Y of dimension *r*, *r>1*, on the set &Pi;(*r*) of *r*-dimensional vectors y with distinct nonnegative integer elements no greater than *r-1*.  The model here is an alternative parametrization of a model described in a paper by H. Stern in 1990 in *The Journal of the American Statistical Association*, volume 85, pages 558-564.  The digital object identifier is 10.2307/2289798.  The parameter vector &beta; has dimension *r-1*.  The vector Y has elements *Y<sub>i</sub>* for nonnegative integers less than *r*. The probability *P(Y<sub>0</sub>=y)* that *Y<sub>0</sub>=y* is positive for nonnegative integers *y<r*, and exp(&beta;<sub>*y*</sub>)=*P(Y<sub>0</sub>=y+1)/P(Y<sub>0</sub>=0)* for nonnegative integers *y<r-1*. If *i* is a positive integer less than *r-2*, let *y<sub>h</sub>*, *0&leq; h<i*, be distinct nonnegative integers less than *r*, and let <i>y</i> and <i>z</i> be distinct nonnegative integers less than <i>r</i> that are unequal to any of the <i>y<sub>h</sub></i>. Then  <i>P(Y<sub>0</sub>=y)/P(Y<sub>0</sub>=z)</i> is the ratio of the probability that <i>Y<sub>i</sub>=y</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i> and the probability that <i>Y<sub>i</sub>=z</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i>.


* ranklogit0.cpp finds the log likelihood component  for a random vector Y of dimension *r*, *r>1*, on the set &Pi;(*r*) of *r*-dimensional vectors y with distinct nonnegative integer elements no greater than *r-1*.  The model here is an alternative parametrization of a model described in a paper by H. Stern in 1990 in *The Journal of the American Statistical Association*, volume 85, pages 558-564.  The digital object identifier is 10.2307/2289798.  The parameter vector &beta; has dimension *r-1*.  The vector Y has elements *Y<sub>i</sub>* for nonnegative integers less than *r*. The probability *P(Y<sub>0</sub>=y)* that *Y<sub>0</sub>=y* is positive for nonnegative integers *y<r*, and exp(&beta;<sub>*y*</sub>)=*P(Y<sub>0</sub>=y+1)/P(Y<sub>0</sub>=0)* for nonnegative integers *y<r-1*. If *i* is a positive integer less than *r-2*, let *y<sub>h</sub>*, *0&leq; h<i*, be distinct nonnegative integers less than *r*, and let <i>y</i> and <i>z</i> be distinct nonnegative integers less than <i>r</i> that are unequal to any of the <i>y<sub>h</sub></i>. Then  <i>P(Y<sub>0</sub>=y)/P(Y<sub>0</sub>=z)</i> is the ratio of the probability that <i>Y<sub>i</sub>=y</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i> and the probability that <i>Y<sub>i</sub>=z</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i>.

* ranklogitlik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which the response vector Y in &Pi;(*r*), *r* an integer greater than 1, given the predictor matrix X of dimension *r-1* by *p* has the distribution of a random vector in $\Pi;(*r*) with an associated parameter o+X&beta; for some unknown vector &beta; of dimension *p* and some known vector o of dimension *r-1*.  The parameterization is defined as  in ranklogit.cpp.

* ranklogitlik1.cpp finds the log likelihood and associated gradient for a model in which the response vector Y in &Pi;(*r*), *r* an integer greater than 1, given the predictor matrix X of dimension *r-1* by *p* has the distribution of a random vector in $\Pi;(*r*) with an associated parameter o+X&beta; for some unknown vector &beta; of dimension *p* and some known vector o of dimension *r-1*.  The parameterization is defined as  in ranklogit1.cpp.

* ranklogitlik0.cpp finds the log likelihood  for a model in which the response vector Y in &Pi;(*r*), *r* an integer greater than 1, given the predictor matrix X of dimension *r-1* by *p* has the distribution of a random vector in $\Pi;(*r*) with an associated parameter o+X&beta; for some unknown vector &beta; of dimension *p* and some known vector o of dimension *r-1*.  The parameterization is defined as  in ranklogit0.cpp.

* ranklogitmle.cpp finds the maximum log likelihood, maximum-likelihood estimate, and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a model defined as in ranklogitlik.cpp.

* ranklogitmle1.cpp finds the maximum log likelihood and maximum-likelihood estimate for a model defined as in ranklogitlik1.cpp.


* gradf.cpp finds the log likelihood component, gradient, and Hessian matrix for a polytomous random variable with a general graded parameterization.

* gradf1.cpp finds the log likelihood component and gradient for a polytomous random variable with a general graded parameterization.

* gradf0.cpp finds the log likelihood component  for a polytomous random variable with a general graded parameterization.

* graded.cpp finds the log likelihood component, gradient, and Hessian matrix for a polytomous random variable with a graded parameterization specified  by gradf.cpp, gumbelf012.cpp, logisticf012.cpp, and normalf012.cpp.  The external char variable choice determines which parameterization is used.

* graded1.cpp finds the log likelihood component and gradient for a polytomous random variable with a graded parameterization specified  by gradf1.cpp, gumbelf01.cpp, logisticf01.cpp, and normalf01.cpp.   The external char variable choice determines which parameterization is used.

* graded0.cpp finds the log likelihood component  for a polytomous random variable with a graded parameterization specified  by gradf0.cpp, gumbelf0.cpp, logisticf0.cpp, and normalf0.cpp.   The external char variable choice determines which parameterization is used.


* gradedlik.cpp finds the log likelihood and associated gradient and Hessian matrix for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  The parameterization is specified for each observation by the external char array choices that defined the char variable choice used in graded.cpp.

* gradedlik1.cpp finds the log likelihood and associated gradient  for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  The parameterization is specified for each observation by the external char array choices that defined the char variable choice used in graded1.cpp.



* gradedlik0.cpp finds the log likelihood  for a model in which the response variable *Y* with nonnegative integer values less than the integer *r>1* conditional on the *r-1* by *p* predictor matrix X is distributed as a polytomous random variable with associated parameter o+X&beta;, where &beta; is an unknown  vector of dimension *p* and o is a known vector of dimension *r-1*.  The parameterization is specified for each observation by the external char array choices that defined the char variable choice used in graded0.cpp.

* gradedmle.cpp finds the maximum log likelihood, maximum-likelihood estimate, and Hessian matrix of the log likelihood at the maximum-likelihood estimate for a model defined as in gradedlik.cpp.

* gradedmle1.cpp finds the maximum log likelihood and maximum-likelihood estimate  for a model defined as in gradedlik1.cpp.


* gumbelf012.cpp provides the distribution function, first derivative, and second derivative for the standard Gumbel distribution.

* gumbelf01.cpp provides the distribution function and first derivative for the standard Gumbel distribution.

* gumbelf0.cpp provides the distribution function for the standard Gumbel distribution.


* logisticf012.cpp provides the distribution function, first derivative, and second derivative for the standard logistic distribution.

* logisticf01.cpp provides the distribution function and first derivative for the standard logistic distribution.

* logisticf0.cpp provides the distribution function  for the standard logistic distribution.


* normalf012.cpp provides the distribution function, first derivative, and second derivative for the standard normal distribution.

* normalf01.cpp provides the distribution function and first derivative for the standard normal distribution.

* normalf0.cpp provides the distribution function for the standard normal distribution.



### Functions for maximization of the log likelihood for response variables with continuous distributions.

These functions are in the repository directory **continuous**.  


* cont.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard continuous distribution and for a two-dimensional parameter vector &beta; of dimension 2. The standard distribution is defined as in gumbel.cpp, logistic.cpp, or normal.cpp. The choice of standard distribution is determined by the char variable choice.

* cont1.cpp finds the log likelihood component and associated gradient at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard distribution and for a two-dimensional parameter vector &beta; of dimension 2.  The standard distribution is defined as in gumbel1.cpp, logistic1.cpp, or normal1.cpp. The choice of standard distribution is determined by the char variable choice.

* cont0.cpp finds the log likelihood component  at a real number *y* for a random variable distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard distribution and for a two-dimensional parameter vector &beta; of dimension 2.  The standard distribution is defined as in gumbel0.cpp, logistic0.cpp, or normal0.cpp. The choice of standard distribution is determined by the char variable choice.


* contlik.cpp finds the log likelihood and associated gradient and Hessian matrix at a vector &beta; for a linear model with response variable *Y*  given the predictor matrix X of dimension 2 by *p* with an associated parameter X&beta; for some vector &beta; of dimension *p*.  For each observation, the char array choices defines the char variable choice used as in cont.cpp to determine the parameterization.

* contlik1.cpp finds the log likelihood and associated gradient at a vector &beta; for a linear model with response variable *Y*  given the predictor matrix X of dimension 2 by *p* with an associated parameter X&beta; for some vector &beta; of dimension *p*.  For each observation, the char array choices defines the char variable choice used as in cont1.cpp to determine the parameterization.

* contlik0.cpp finds the log likelihood at a vector &beta; for a linear model with response variable *Y*  given the predictor matrix X of dimension 2 by *p* with an associated parameter X&beta; for some vector &beta; of dimension *p*.  For each observation, the char array choices defines the char variable choice used as in cont0.cpp to determine the parameterization.



* contmle.cpp finds the maximum likelihood, maximum likelihood estimates, and associated Hessian matrix at the maximum likelihood estimate for a model defined as in contlik.cpp.  The Newton-Raphson algorithm of nrbv.cpp is used.

* contmle1.cpp finds the maximum likelihood and maximum likelihood estimates for a model defined as in contlik1.cpp.  The gradient ascent algorithm of gradascentb.cpp is employed.




* gumbel.cpp finds the log likelihood component and associated gradient and Hessian matrix at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.

* gumbel1.cpp finds the log likelihood component and associated gradient  at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.

* gumbel0.cpp finds the log likelihood component  at a real number *y* with density g(&beta;(0)+&beta;(1)*z*)&beta;(1), where g is the density of the standard Gumbel distribution, for a parameter vector &beta; of dimension 2.


* gumbel012.cpp finds the log density, first derivative of the log density, and second derivative of the log density for the standard Gumbel distribution.

* gumbel01.cpp finds the log density and first derivative of the log density for the standard Gumbel distribution.

* gumbel00.cpp finds the log density  for the standard Gumbel distribution.



* locationscale.cpp finds the log likekihood component, gradient, and Hessian matrix for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a known standard distribution such as a standard normal distribution for a two-dimensional vector &beta;.

* locationscale1.cpp finds the log likekihood component and gradient for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a known standard distribution such as a standard normal distribution for a two-dimensional vector &beta;.

* locationscale0.cpp finds the log likekihood component for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a known standard distribution such as a standard normal distribution for a two-dimensional vector &beta;.


* logistic012.cpp finds the log density, first derivative of the log density, and second derivative of the log density for the standard logistic distribution.

* logistic01.cpp finds the log density and first derivative of the log density  for the standard logistic distribution.

* logistic00.cpp finds the log density   for the standard logistic distribution.


* logistic.cpp finds the log likekihood component, gradient, and Hessian matrix for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard logistic distribution  for a two-dimensional vector &beta;.

* logistic1.cpp finds the log likekihood component and gradient for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard logistic distribution  for a two-dimensional vector &beta;.

* logistic0.cpp finds the log likekihood component for a continuous random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard logistic distribution  for a two-dimensional vector &beta;.



* normal012.cpp finds the log density, first derivative of the log density, and second derivative of the log density for the standard normal distribution.

* normal01.cpp finds the log density and first derivative of the log density for the standard normal distribution.

* normal00.cpp finds the log density  for the standard normal distribution.


* normal.cpp finds the log likekihood component, gradient, and Hessian matrix for a  random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard normal distribution  for a two-dimensional vector &beta;.

* normal1.cpp finds the log likekihood component and gradient for a  random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard normal distribution  for a two-dimensional vector &beta;.

* normal0.cpp finds the log likekihood component  for a  random variable *y* that is distributed as &beta;(0)+&beta;(1)*z* for a random variable *z* with a standard normal distribution  for a two-dimensional vector &beta;.

* normalv.cpp finds the log likekihood component, gradient, and Hessian matrix  for a  random vector y of dimension *d*>0 that is distributed as v+Az for a vector v of dimension *d*, a lower-triangular *d* by *d* matrix A, and a random vector z with a standard multivariate normal distribution.  The associated parameter vector of dimension *d*(*d*+3)/2 has initial elements equal to the elements of v and remaining elements equal to the elements of lower triangle of A.

* normalv1.cpp finds the log likekihood component and gradient for a
 random vector y of dimension *d*>0 that is distributed as v+Az for a vector v of dimension *d*, a lower-triangular *d* by *d* matrix A, and a random vector z with a standard multivariate normal distribution. The associated parameter vector of dimension *d*(*d*+3)/2 has initial elements equal to the elements of v and remaining elements equal to the elements of lower triangle of A.
.

* normalv0.cpp finds the log likekihood component for a  random vector y that is distributed as of dimension *d*>0 that is distributed as v+Az for a vector v of dimension *d*, a lower-triangular *d* by *d* matrix A, and a random vector z with a standard multivariate normal distribution. The associated parameter vector of dimension *d*(*d*+3)/2 has initial elements equal to the elements of v and remaining elements equal to the elements of lower triangle of A.

* normalvlik.cpp finds the log likekihood, gradient, and Hessian matrix  for a  model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random vector with a parameter vector o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv.cpp.

* normalvlik1.cpp finds the log likekihood and gradient for a  model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random vector with a parameter vector o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv1.cpp.

* normalvlik0.cpp finds the log likekihood for a  model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random vector with a parameter vector o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv0.cpp.

* normalvmle.cpp finds the log likekihood, maximum-likelihood estimate, and corresponding Hessian matrix  for a  model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random vector with a parameter vector o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv.cpp.

* normalvmle1.cpp finds the log likekihood and maximum-likelihood estimate for a  model for *n* continous response vectors Y<sub>i</sub>, *0&le;i<n*, of positive and finite dimension *d* and corresponding  *q* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer and *q=d(d+3)/2*.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a multivariate normal random vector with a parameter vector o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *q*.  The parameter vector is defined as in normalv1.cpp.

### Functions related to item-response theory

* dquant.cpp is used to adjust eigenvectors of correlation matrices to obtain slope estimates for two-parameter item-response models involving binary or Poisson response variables.

* invnorm.cpp finds the quantile function of a standard normal distribution.

* invquantal.cpp finds the quantile function for several standard continuous distributions and also provides a logarithmic transformation.  The selection of output depends on a char  external variable choice defined as in quantal.cpp.

* normf.cpp   finds the log-likelihood and associate derivatives for a trivial probit model used in invnorm.cpp to find the quantal function for the standard normal distribution.

* start2pq.cpp finds starting values for a two-parameter item response model with binary or Poisson responses and a standard normal latent variable.
