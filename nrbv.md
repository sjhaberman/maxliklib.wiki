## nrbv.cpp
The function nrbv.cpp uses a modified Newton-Raphson algorithm for maximization of a strictly concave real function f.value defined, for some known positive integer dimension *p*, on a nonempty open convex subset of the space of *p*-dimensional vectors.  The maximum norm |x| of a *p*-dimensional vector x is the maximum absolute value of an element of x.  The algorithm assumes that, if |x| approaches &infin; or x approaches the boundary of the convex set, f.value(x) approaches -&infin;, so that f.value has only one critical point.  In addition, the Hessian matrix of f.value is assumed continuously differentiable and negative-definite.  The algorithm of nrbv.cpp provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case f.value does not increase in a satisfactory fashion.

The function declaration for nrbv.cpp is

 nrvvarb nrbv(const int maxit,const int maxits, const double tol,const vec start, const double stepmax,const double b, function<fd2bv(vec)> f)

The function nrbv.cpp returns a struct object with members locmax, max, grad, hess, and fin. Here locmax is the location of the maximum of f.value, max is the maximum value of f.value, grad is the gradient of f.value at locmax, hess is the Hessian matrix of f.value at locmax, and fin is a bool variable that is true if, and only if, start is in the convex set.  The value of grad should be close to the *p*-dimensional vector with all elements 0, but typically some elements of grad are not exactly 0 due to the fact that the algorithm only approximates the maximum.  Vector and matrix definitions use the Armadillo library.

The arguments of nrbv.cpp are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations should be positive.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.  Should be positive.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* f: a function on the *p*-dimensional vector space with value a struct object with members f.value, f.grad, f.hess, and f.fin, where f.value is the function value, f.grad is the gradient of f.value, f.hess is the Hessian matrix of f.value, and f.fin is a bool variable that is true if, and only if, the argument is in the convex set.
 
The function uses an iterative algorithm that yields a series of approximations to the location of the maximum.  The algorithm stops at any iteration at which the approximation yields a gradient with all elements 0.  Each main iteration is normally a standard iteration of the Newton-Raphson algorithm; however, a number of exceptions exist. The normal step in the Newton-Raphson algorithm is modified if it results in a step with maximum norm greater than stepsize.  In addition, if the step used does not adequately increase the function value, an algorithm based on that in nrb.cpp is employed to find a multiple of the step that does adequately increase the function value.  The maximum number of iterations in this secondary maximization is maxits.

The algorithm is closely related to one in Chapter 3 of the 1974 book, The Analysis of Frequency Data, by Shelby J. Haberman.

The function nrbv.cpp uses nrbwv.cpp, newton.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is required.
