## nrbvs.cpp
The function nrbvs.cpp uses a modified Newton-Raphson algorithm for maximization of a real function f.value defined, for some known positive integer dimension *p*, on a nonempty open convex subset of the space of *p*-dimensional vectors.  The maximum norm |x| of a *p*-dimensional vector x is the maximum absolute value of an element of x.  The algorithm assumes that f.value has only one critical point and, if |x| approaches &infin; or x approaches the boundary of the convex set, f.value(x) approaches -&infin;, so that f.value has a unique maximum.  It is also assumed that f.value has only one critical point along each line.  In addition, the Hessian matrix f.hess of f.value is assumed continuously differentiable.  As is the case with nrbs.cpp, the algorithm of nrbvs.cpp provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case f.value does not increase in a satisfactory fashion or in case f.value is not increasing in the direction of the Newton-Raphson step. If f.hess is not negative definite, gradient ascent is used.  The function nrbvs.cpp requires Armadillo.

The function declaration for nrbvs.cpp is

 nrvvarb nrbsvs(const int maxit,const int maxits, const double tol,const vec start, const double stepmax,const double b, const double mult,const double mult,function<fd2bv(vec)> f)

The function nrbvs.cpp returns a struct object with members locmax, max, grad, hess, and in. Here locmax is the location of the maximum of f.value, max is the maximum value of f.value, grad is the gradient of f.value at locmax, hess is the Hessian matrix of f.value at locmax, and fin is a bool variable that is true if, and only if, the starting vector start is in the convex set.  The value of grad should be close to the *p*-dimensional vector with all elements 0, but typically some elements of grad are not exactly 0 due to the fact that the algorithm only approximates the maximum.  Vector and matrix definitions use the Armadillo library.

The arguments of nrvs.cpp are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations should be positive.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* mult: a positive multiplier used to test for ill-conditioning of the Hessian matrix.  This number is typically small, say about 0.000001.
* f: a function on the *p*-dimensional vector space with value a struct object with members f.value, f.grad, f.hess, and f.fin, where f.value is the function value, f.grad is the gradient of f.value, f.hess is the Hessian matrix of f.value, and f.fin is a bool variable that is true if, and only if, the argument is in the convex set.

The function uses an iterative algorithm that yields a series of approximations to the location of the maximum.  The algorithm stops at any iteration at which the approximation yields a gradient with all elements 0.  Each main iteration is normally a standard iteration of the Newton-Raphson algorithm; however, a number of exceptions exist. The normal step in the Newton-Raphson algorithm is modified if f.hess is not negative definite, if it results in a step with maximum norm greater than stepsize or if f.value does not have a positive directional derivative at the current iteration in the direction of the step for the Newton-Raphson algorithm.  In these cases, an iteration uses steepest ascent.  In addition, if the step used does not adequately increase the function value, an algorithm based on that in nr.cpp is employed to find a multiple of the step that does adequately increase the function value.  The maximum number of iterations in this secondary maximization is maxits.

The algorithm is closely related to one in Chapter 3 of the 1974 book, The Analysis of Frequency Data, by Shelby J. Haberman.

The function nrvs.cpp uses nrswv.cpp, newtons.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is required.
