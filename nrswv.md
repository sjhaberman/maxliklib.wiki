## nrswv.cpp
The C++ function nrswv.cpp uses a modified Newton-Raphson algorithm to maximize a twice continuously-differentiable real function f.value on the real line.  In contrast to nr.cpp, the function f.value to be maximized need not be strictly concave; however, f.value(x)  should approach -&infin; as |x| approaches &infin;, and f.value should have only one critical point.  As in nrs.cpp, the algorithm used in nrs.cpp provides some basic procedures to stabilize the Newton-Raphson algorithm.

The function declaration is

 nrvvar nrs(const int maxit, const double stepmax,const double b, vec v,nrvvar varx,function<fd2v(double)> f)

 The function returns a struct object with members locmax, max, grad, and hess.  Here locmax is the vector varx.locmax+$alpha;v) that maximizes f.value(varx.locmax+av) over real numbers a, max is  f.value(varx.locmax+&alpha;v), grad is the gradient of f.value at varx.locmax+&alpha;v, and hess is the negative-definite and continuous Hessian matrix of f.value at varx.locmax+&alpha;v. The function arguments are the following:
 * maxit: the maximum number of iterations should be positive.
 * stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
 * b: an indicator greater than 1 for satisfactory behavior of an iteration.
 * v: the direction to use. f.value(vecmax.locmax+av)is increasing in a at 0.
 * f: a function on the *p*-dimensional real vectors with values f.value, the function to be maximized; f.grad, the gradient of f.value, and f.hess, the Hessian matrix of f.value.

 The function uses an iterative algorithm very similar to the algorithm of nrs.cpp.  The algorithm terminates at the location varx.locmax+av if b times the absolute value of the dot product of v and the gradient of f.value at varx.locmax+av) is no greater than f.value(varx.locmax+av)-f.value(varx.locmax).
 The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

 In addition to Armadillo, the function nrswv.cpp requires davidon.cpp, linear.cpp, newtons.cpp, modit.cpp, and rebound.cpp.
