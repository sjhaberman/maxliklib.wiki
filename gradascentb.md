## gradascent.cpp
The function gradascentb.cpp uses a gradient-ascent algorithm for maximization of a differentiable real function f.value defined, for some known positive integer dimension *p*, on a nonempty open convex subset the space of *p*-dimensional vectors.  The maximum norm |x| of a *p*-dimensional vector x is the maximum absolute value of an element of x.  The algorithm assumes that, if |x| approaches &infin; and x is in the convex set, f.value(x) approaches -&infin;.  If x is in the convex set and approaches a boundary point of the set, then f.value(x) also approaches -&infin;.  The function f.value has only one critical point.  In addition, along any line, f.value has a unique critical point.

The function declaration for gradascentb.cpp is

twopointgvarb gradascentb(const int maxit,const int maxits,
        const double tol,const vec start,
        const double stepmax,const double b,
        function<fd1bv(vec)> f)

The function gradascentb.cpp returns a struct object with members locmax, max, grad, and fin. Here locmax is the location of the maximum of f.value, max is the maximum value of f.value, grad is the gradient of f.value at locmax, and fin is true if, and only if, start is in the convex set.  The value of grad should be close to the *p*-dimensional vector with all elements 0, but typically some elements of grad are not exactly 0 due to the fact that the algorithm only approximates the maximum.  Vector and matrix definitions use the Armadillo library.

The arguments of gradascentb.cpp are the following:

* maxit: the maximum number of main iterations should be positive.
* maxits: the maximum number of secondary iterations should be positive.
* tol: the largest positive change in function value in a main iteration that indicates satisfactory convergence.  Should be positive.
* start: the starting vector.
* stepmax: the maximum permitted positive absolute change in the location for a step of the Newton-Raphson algorithm.
* b: an indicator greater than 1 for satisfactory behavior of an iteration.
* f: a function on the *p*-dimensional vector space with value a struct object with members value, grad, and fin, where value is the function value at the argument,  grad is the corresponding gradient, and fin is  a bool variable that is true if, and only if, the argument is in the convex set.

The function uses an iterative algorithm that yields a series of approximations to the location of the maximum.  The algorithm stops at any iteration at which the approximation yields a gradient with all elements 0.  The multiple of the gradient used in a primary step is found by use of the iterative algorithm of twopointbg.cpp in which no more than maxits secondary iterations are permitted.

The function gradascentb.cpp uses twopointbg.cpp, davidon.cpp, linear.cpp, modit.cpp, and rebound.cpp.  Armadillo is required.
