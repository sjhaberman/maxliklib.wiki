Welcome to the maxliklib wiki!
# Maxliklib: C++ functions for use in maximum likelihood
## Maxliklib provides a library of C++ functions for use in maximum likelihood. The library builds on the Armadillo library found at http://arma.sourceforge.net.  The Armadillo library is described in a paper, " Armadillo: a template-based C++ library for linear algebra,"  by Conrad Sanderson and Ryan Curtis in 2016 in the _Journal of Open Source Software_, 1, 26.  https://doi.org/10.1007/978-3-319-96418-8_50.  All numerical variables in maxliklib have type int or double.  Compilations are made with the flag -std=c++11 for the C++11 standard library.  When a function has a line "#include<armadillo>," then compiling and linking requires use of the Armadillo library.


## nr.cpp and associated header file nr.h
nr.cpp provides a Newton-Raphson algorithm for maximization of a strictly concave function of a single variable.  The function provides some basic procedures to stabilize the Newton-Raphson algorithm by limiting step size and by modifying the algorithm in case the function value does not increase in a satisfactory fashion.

The function is
nrvar nr(const int maxit,const double tol,const double start,
         const double stepmax,const double b,
         function<fd2(double)> f)

Output nrvar is a struct object with members locmax, max, der1, and der2.  Here locmax is the location of the maximum, max is the maximum value of the function, der1 is the first derivative of the function at the maximum, and der2 is the second derivative of the function. The function arguments are the following:
* maxit: the maximum number of iterations
* tol: the largest positive change in function value in a normal iteration that indicates satisfactory convergence
* start: the starting value.
* stepmax: the maximum permitted change in the location between successive iterations
* b: an indicator for satisfactory behavior of an iteration
* f: a function on a double-precision argument with value a struct object with members f.value, f.der1, and f.der2, where f.value is the function value, f.der1 is the first derivative, and f.der2 is the second derivative.

The function uses an iterative algorithm.  Each iteration is normally a standard iteration of the Newton-Raphson algorithm; however, a number of exceptions exist.  Because the function under consideration is strictly concave, any approximation to the location of the maximum with a positive derivative of the function must be less than the location, while any approximation to the location with a negative derivative must exceed the location.  Therefor bounds for the location may be obtained after each iteration.  Prior to the initial iteration, these bounds are the smallest negative number in double precision and the largest positive number in double precision.  No iteration is permitted to be outside these bounds.  If a step of the Newton-Raphson algorithm leads to an approximation of the location below the existing lower bound, then the approximation is truncated to the lower bound.  If the step leads to an approximation greater than the existing upper bound, then the approximation is truncated to the upper bound.  In addition, an iteration is only satisfactory if the derivative is 0, in which case convergence has been achieved, or if b times the absolute value of the derivative is no greater than the increase in the function value relative to the previous iteration.