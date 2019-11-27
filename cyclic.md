## cyclic.cpp
The function cyclic.cpp uses cyclic ascent for maximization of a strictly concave real function f.value defined, for some known positive integer dimension *p*, on the space of *p*-dimensional vectors.  The maximum norm |x| of a *p*-dimensional vector x is the maximum absolute value of an element of x.  The algorithm assumes that, if |x| approaches &infin;, f.value(x) approaches -&infin;, so that f.value has only one critical point.  In addition, the Hessian matrix of f.value is assumed continuously differentiable and negative-definite.  

The function declaration for cyclic.cpp is

cyclevar cyclic(const int maxit,const int maxits, const double tol,const vec start, const double stepmax,const double b, function<fd2(int,vec)> f)

The function cyclic.cpp returns a struct object with members locmax, max, grad, and diaghess. Here locmax is the location of the maximum of f.value, max is the maximum value of f.value, grad is the gradient of f.value at locmax, and diaghess is the vector of diagonal elements of the Hessian matrix of f.value at locmax.  The value of grad should be close to the *p*-dimensional vector with all elements 0, but typically some elements of grad are not exactly 0 due to the fact that the algorithm only approximates the maximum.  Vector and matrix definitions use the Armadillo library.

The arguments of cyclic.cpp are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations should be positive.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.  Should be positive.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* f: a function on the nonnegative integers *j* less than *p*  and on the space of *p*-dimensional vectors x with value a struct object with members f.value, f.der1, and f.der2, where f.value is the function value at x, f.der1 is element *j* of the gradient of f.value at x, and f.der2 is diagonal element *j* of the Hessian matrix at x of f.value.

The function uses cyclic ascent to yield a series of approximations x<sub>jt</sub>, 0&leq; *j* < *p*, *t*&geq;0, to the location of the maximum.  The algorithm stops at the end of any iteration cycle at which the approximation yields a gradient with all elements 0.  Each iteration cycke contains *p* steps *j* from 0 to *p-1*.  Each such step uses the modified Newton-Raphson algorithm to obtain an approximate maximum of f.value(is normally a standard iteration of the Newton-Raphson algorithm; however, a number of exceptions exist. The normal step in the Newton-Raphson algorithm is modified if it results in a step with maximum norm greater than stepsize.  In addition, if the step used does not adequately increase the function value, an algorithm based on that in nr.cpp is employed to find a multiple of the step that does adequately increase the function value.  The maximum number of iterations in this secondary maximization is maxits.

The algorithm is closely related to one in Chapter 3 of the 1974 book, The Analysis of Frequency Data, by Shelby J. Haberman.

The function cyclic.cpp uses nrcv.cpp, newton.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is required.
