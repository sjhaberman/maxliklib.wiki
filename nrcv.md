## nrcv.cpp
nrcv.cpp provides a Newton-Raphson algorithm for maximization of a real strictly concave function f.value on the space of *p*-dimensional vectors along a line.  The function f.value(x) approaches -&infin;  when the maximum norm |x| approaches &infin;.  The algorithm begins with a fixed vector x and considers maximization of f.value(x+*a*&delta;<sub>*j*</sub>), where &delta;<sub>*j*</sub>, 0&leq;*j*<*p*, is the *p*-dimensional vector with element *j* equal to 1 and all other elements equal to 0.  The algorithm used by nrcv.cpp is very similar to the algorithm in nr.cpp.  It provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion.

The function declaration is

cyclevarp nrcv(const int maxit,const double stepmax,const double b,
         j,cyclevarp varxp,function<fd2(int,vec)> f)

The function returns a struct object with members locmax, max, der1, and der2.  For the starting value x, locmax is the vector y=x+*a*&delta;<sub>*j*</sub> that approximately maximizes f.value(x+*a*&delta;<sub>*j*</sub>) over real numbers *a*, max is  f.value(y), der1 is element *j* of the gradient of f.value at y, and der2 is diagonal element *j* of the Hessian matrix of f.value at y. The function arguments are the following:
* maxit: the maximum number of iterations should be positive.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* j: the element of the vector that is permitted to vary.
* varxp: a struct with values locmax equal to the starting value x, max equal to the value of f.value at the starting value, der1 equal to element *j* of the gradient of f.value at the starting value, and der2 is diagonal element *j* of the Hessian matrix at the starting value.
* f: a function on the nonnegative integers *j* less than *p* and on the *p*-dimensional real vectors x with values value at f.value, the function to be maximized; der1, element *j* of the gradient of f.value, and der2, diagonal element *j* of the the Hessian matrix of f.value.

The function uses an iterative algorithm very similar to the algorithm of nr.cpp.  The algorithm terminates at the location y=x+*a*&delta;<sub>*j*</sub> if b times the absolute value of a and element *j* of the gradient of f.value at y is no greater than f.value(y)-f.value(x).
The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

In addition to Armadillo, the function nrwv.cpp requires davidon.cpp, linear.cpp, newton.cpp, modit.cpp, and rebound.cpp.
