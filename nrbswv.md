## nrbswv.cpp
The C++ function nrbswv.cpp uses a modified Newton-Raphson algorithm to maximize a twice continuously-differentiable real function f.value on a nonempty open convex subset of a vector space of dimension *p* along the intersection of the convex set and a line within the set of *p*-dimensional vectors.  The function f.value is assumed to satisfy the conditions of nrbsv.cpp.  As in nrbs.cpp, the algorithm used in nrbs.cpp provides some basic procedures to stabilize the Newton-Raphson algorithm.

The function declaration is

 nrvvar nrbswv(const int maxit, const double stepmax,const double b, vec v,nrvvar varx,function<fd2bv(double)> f)

 The function returns a struct object with members locmax, max, grad, hess, and fin.  Here locmax is the vector varx.locmax+&alpha;v) that maximizes f.value(varx.locmax+<i>a</i>v) over real numbers *a* such that varx.locmax+<i>a</i>v is in the interval, max is  f.value(varx.locmax+&alpha;v), grad is the gradient of f.value at varx.locmax+&alpha;v, hess is the negative-definite and continuous Hessian matrix of f.value at varx.locmax+&alpha;v, and fin is the bool variable that is true if, and only if, the starting value varx.locmax is in the convex set. The function arguments are the following:
 * maxit: the maximum number of iterations should be positive.
 * stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
 * b: an indicator greater than 1 for satisfactory behavior of an iteration.
 * v: the direction to use. The function f.value(vecmax.locmax+<i>a</i>v)is increasing in *a* at 0.
 * varx: a struct with values varx.locmax equal to the starting value, varx.max equal to the value of f.value at the starting value, varx.grad equal to the gradient of f.value at the starting value, varx.hess equal to theh Hessian matrix at the starting value, and varx.fin a bool variable that is true if, and only if, the starting value is in the convex set.
 * f: a function on the *p*-dimensional real vectors with values f.value, the function to be maximized; f.grad, the gradient of f.value, f.hess, the Hessian matrix of f.value, and f.fin, a bool variable that is true if, and only if, the argument is in the convex set.

 The function uses an iterative algorithm very similar to the algorithm of nrs.cpp.  The algorithm terminates at the location varx.locmax+<i>a</i>v if b times the absolute value of the dot product of v and the gradient of f.value at varx.locmax+<i>a</i>v) is no greater than f.value(varx.locmax+<i>a</i>v)-f.value(varx.locmax).
 The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

 In addition to Armadillo, the function nrswv.cpp requires davidon.cpp, linear.cpp, newtons.cpp, modit.cpp, and rebound.cpp.
