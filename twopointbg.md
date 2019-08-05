## twopointbg.cpp
twopointbg.cpp provides an algorithm for maximization of a real function f.value along a line within a nonempty open convex subset of *p*-dimensional vector space.  For a nonzero vector v of finite and positive dimension *p* and a vectot x is the convex set, the function f.value(x+<i>a</i>v) is defined on an open interval of real *a* and approaches -&infin;  whenever a approaches the upper or lower interval bound.  It is assumed that f.value(x+<i>a</i>v) has a unique critical point in the interval of definition. The algorithm involves cubic interpolation based on the value and gradient of f.value at two points, so it is most suitable for functions that are thrice continuously differentiable. The algorithm used by twopointbg.cpp provides some basic procedures to stabilize the algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion or the argument is not in the interval.

The function declaration is

twopointgvarb twopointbg(const int maxits,vec v,twopointgvarb varx,
         const double stepmax,const double b,
         function<fd1bv(vec)> f)

The function returns a struct object with members locmax, max, grad, and fin.  Here locmax is the location varx.locmax+&alpha;v of the maximum max of f.value(varx.locmax+<i>a</i>v) for real *a* in the interval, grad is the gradient of f.value at varx.locmax+&alpha;v, and fin is a bool variable which is true if, and only if, x is in the convex set. The function arguments are the following:
* maxits: the maximum number of iterations should be positive.
* v: the direction of maximization.
* varx is a struct with members locmax, max, grad, and fin.  Here locmax is x, max is f.value(x), grad is the gradient at x, and fin is a bool variable which is true if, and only if, x is in the convex set.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* f: a function on the *p*-dimensional vectors with value a struct object with members value, grad, and fin; where value is the function value, and grad is the gradient of the function, and fin is true if, and only if, the argument is in the convex set.

Each iteration normally involves a cubic interpolation based on the function value and directional derivative at two distinct points.  The procedure is based on a technical report by W. C. Davidon in 1959 entitled *Variable Metric Method for Minimization*.  The document is from Argonne National Laboratory and has number ANL-5990 and doi 10.2172/4222000.

In cases in which the cubic interpolation is not feasible, a linear interpolation based on directional derivatives is used to approximate the location of the maximum.  If the linear interpolation is also not feasible, then the midpoint of the two points is used. Because the function under consideration has only one critical point,  bounds for the location of the maximum along the interval may be obtained after each iteration.  Prior to the initial iteration, these bounds are initially set to the smallest negative number in double precision and the largest positive number in double precision.  The lower bound is then modified according to the signs of the directional derivatives.  Bounds are updated after each iteration.  In addition, no change in the new location used in place of the most recent previous location is allowed to exceed stepmax in magnitude. Furthermore, an iteration is only satisfactory if the derivative is 0, in which case convergence has been achieved, or if b times the absolute value of the derivative is no greater than the increase in the function value relative to the previous iteration.  If the iteration is satisfactory, then the algorithm terminates. If the step is not satisfactory and the new and old derivatives have opposite signs, then the location of the maximum is approximated by fitting a cubic function to the new and old directional derivatives and new and old function values.  If the cubic fit is not possible, then linear interpolation is used with the old and new directional derivatives.  If that interpolation cannot be used, then the midpoint of the new and old values is tried.

The algorithm is closely related to one in Chapter 3 of the 1974 book, _The Analysis of Frequency Data_, by Shelby J. Haberman.

The function twopointbg.cpp requires davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is needed.
