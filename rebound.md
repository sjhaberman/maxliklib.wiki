## rebound.cpp
rebound updates the lower and upper bounds for maximization of a differentiable real function on the real line with a unique critical point with a limit of -&infin; as the absolute value of the function argument approaches &infin;.a

The function declaration is

void rebound(double x,double der,double &lower,double &upper)

Here x is the current location, der is the function derivative at x, lower is the lower bound, and upper is the upper bound.  These bounds can be updated by rebound.cpp.  If der is positive, lower is changed to x.  If der is negative, upper is changed to x.
