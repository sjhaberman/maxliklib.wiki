## nrb.cpp
nrb.cpp provides a Newton-Raphson algorithm for maximization of a strictly concave function f.value on a nonempty open interval line such that f.value(x) approaches -&infin;  when x approaches the upper or lower interval bound;.  The algorithm used by nrb.cpp provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion.

The function declaration is

nrvarb nrb(const int maxit,const double tol,const double start,
         const double stepmax,const double b,
         function<fd2b(double)> f)

The function returns a struct object with members locmax, max, der1, der2, and fin.  The initial four members have type double, while the last member has type bool.  If fin is false, then the algorithm fails because the starting value is not in the interval.  Otherwise, fin is true, locmax is the location of the maximum of f.value, max is the maximum value of f.value, der1 is the first derivative of f.value at locmax, and der2 is the second derivative of f.value at locmax. The function arguments are the following:
* maxit: the maximum number of iterations should be positive.
* tol: the largest positive change in function value in a normal iteration that indicates satisfactory convergence.
* start: the starting value.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration
* f: a function on a double-precision argument with value a struct object with members f.value, f.der1, and f.der2 of type double and a member f.fin of type bool.  If f.fin is true, f.value is the function value, f.der1 is the first derivative, and f.der2 is the second derivative.  If f.fin is false, then the argument is not in the interval.

The function uses an iterative algorithm.  Each iteration is normally a standard iteration of the Newton-Raphson algorithm; however, a number of exceptions exist.  Because the function under consideration is strictly concave, any approximation to the location of the maximum with a positive derivative of the function must be less than the location, while any approximation to the location with a negative derivative must exceed the location.  Therefore bounds for the location may be obtained after each iteration.  Prior to the initial iteration, these bounds are the smallest negative number in double precision and the largest positive number in double precision.  No iteration is permitted to be outside these bounds.  If a step of the Newton-Raphson algorithm increases or decreases the location approximation by more than stepmax, then the step is truncated to ensure that the new location approximation does not differ from the old one by more than stepmax and to ensure that the new location is within the interval.  In addition, the new location approximation is truncated to the lower bound if the Newton-Raphson step truncated if needed by stepmax is less than the lower bound.  If the step leads to an approximation greater than the existing upper bound, then the approximation is truncated to the upper bound.  In addition, an iteration is only satisfactory if the derivative is 0, in which case convergence has been achieved, or if b times the absolute value of the derivative is no greater than the increase in the function value relative to the previous iteration.  If the step is satisfactory, then iterations cease if the increase in function value for the new approximation of the location is less than tol.  If the step is not satisfactory and the new and old derivatives have opposite signs, then the location of the maximum is approximated by fitting a cubic function to the new and old derivatives and new and old function values.  If the cubic fit is not possible, then linear interpolation is used with the old and new derivatives.  If that interpolation cannot be used, then the midpoint of the new and old values is tried.

The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

The function nrb.cpp requires davidon.cpp, linear.cpp, newton.cpp, modit.cpp, and rebound.cpp.
