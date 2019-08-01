## twopoint.cpp
twopoint.cpp provides an algorithm for maximization of a real function f.value on the real line such that f.value(*x*) approaches -&infin;  when |<i>x</i>| approaches &infin; and there is a unique critical point.  The algorithm involves cubic interpolation based on the value and derivative of f.value at two points, so it is most suitable for functions with three continuous derivatives; however, the algorithm only uses function values and first derivatives.  The algorithm used by twopoint.cpp provides some basic procedures to stabilize the algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion.

The function declaration is

twopointvar twopoint(const int maxit,const double tol,const double start1,
         const double start2,const double stepmax,const double b,
         function<fd1(double)> f)

The function returns a struct object with members locmax, max, and der.  Here locmax is the location of the maximum of f.value, max is the maximum value of f.value, and der is the derivative of f.value at locmax. The function arguments are the following:
* maxit: the maximum number of iterations should be positive.
* tol: the largest positive change in function value in a normal iteration that indicates satisfactory convergence.
* start1: the first starting value.
* start2: the second starting value.  It must be the case that start1 and start2 are different.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* f: a function on a double-precision argument with value a struct object with members f.value and f.der, where f.value is the function value and f.der is the derivative of f.value.

Each iteration normally involves a cubic interpolation based on the function value and derivative at two distinct points.  The procedure is based on a technical report by W. C. Davidon in 1959 entitled *Variable Metric Method for Minimization*.  The document is from Argonne National Laboratory and has number ANL-5990 and doi 10.2172/4222000.

In cases in which the cubic interpolation is not feasible, a linear interpolation based on derivatives is used to approximate the location of the maximum.  If the linear interpolation is also not feasible, then the midpoint of the two points is used. Because the function under consideration has only one critical point,  bounds for the location of the maximum may be obtained after each iteration.  Prior to the initial iteration, these bounds are initially set to the smallest negative number in double precision and the largest positive number in double precision.  The lower bound is then modified if the derivative at start1 or start2 is positive.  The upper bound is modified if the derivative at start1 or start2 is negative.  Bounds are updated after each iteration.  In addition, no change in the new location used in place of the most recent previous location is allowed to exceed stepmax in magnitude. Furthermore, an iteration is only satisfactory if the derivative is 0, in which case convergence has been achieved, or if b times the absolute value of the derivative is no greater than the increase in the function value relative to the previous iteration.  If the step is satisfactory, then iterations cease if the increase in function value for the new approximation of the location is less than tol.  If the step is not satisfactory and the new and old derivatives have opposite signs, then the location of the maximum is approximated by fitting a cubic function to the new and old derivatives and new and old function values.  If the cubic fit is not possible, then linear interpolation is used with the old and new derivatives.  If that interpolation cannot be used, then the midpoint of the new and old values is tried.

The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

The function twopoint.cpp requires davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is not needed.
