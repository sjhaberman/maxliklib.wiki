## newtons.cpp
The C++ function newtons.cpp provides a step in the Newton-Raphson algorithm for maximization of a real function on the real line.

The function declaration is

double newtons(double x,double der1,double der2)

The function arguments are the location x, the derivative der1 at x, and the negative second derivative der2.  The function returns x-der1/der2 if der2 is negative and x+der1 otherwise. Its operation does not require Armadillo.
