## nrwv.cpp
nrwv.cpp provides a Newton-Raphson algorithm for maximization of a real strictly concave function f.value on the space of *p*-dimensional vectors along a line.  The function f.value(x) approaches -&infin;  when the maximum norm |x| approaches &infin;.  The algorithm used by nrwv.cpp is very similar to the algorithm in nr.cpp.  It provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion.

The function declaration is

nrvvar nrwv(const int maxit,const double stepmax,const double b,
         vec v,nrvvar varx,function<fd2v(double)> f)

The function returns a struct object with members locmax, max, grad, and hess.  Here locmax is the vector varx.locmax+&alpha;v) that maximizes f.value(varx.locmax+<i>a</i>v) over real numbers *a*, max is  f.value(varx.locmax+&alpha;v), grad is the gradient of f.value at varx.locmax+&alpha;v, and hess is the negative-definite and continuous Hessian matrix of f.value at varx.locmax+&alpha;v. The function arguments are the following:
* maxit: the maximum number of iterations should be positive.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* v: the direction to use. f.value(vecmax.locmax+<i>a</i>v)is increasing in *a* at 0.
* varx: a struct with values varx.locmax equal to the starting value, varx.max equal to the value of f.value at the starting value, varx.grad equal to the gradient of f.value at the starting value, and varx.hess equal to the Hessian matrix at the starting value.
* f: a function on the *p*-dimensional real vectors with values f.value, the function to be maximized; f.grad, the gradient of f.value, and f.hess, the Hessian matrix of f.value.

The function uses an iterative algorithm very similar to the algorithm of nr.cpp.  The algorithm terminates at the location varx.locmax+av if b times the absolute value of the dot product of v and the gradient of f.value at varx.locmax+<i>a</i>v) is no greater than f.value(varx.locmax+<i>a</i>v)-f.value(varx.locmax).
The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

In addition to Armadillo, the function nrwv.cpp requires davidon.cpp, linear.cpp, newton.cpp, modit.cpp, and rebound.cpp.
