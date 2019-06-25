## modit.cpp
modit.cpp truncates iteration to confirm to limits on step size and bounds in the case of a real function of one variable with a unique critical point and a limit of -&infin; as the absolute value of the function argument approaches &infin;.a

The function declaration is

double modit(double x0,double x1,double stepmax,double lower,double upper)

Here x0 is the previous location, x1 is the proposed new location, stepmax is the positive limit on step size, lower is the lower bound, and upper is the upper bound.  The function returns a value y such that y is normally x1 but is truncated above so that it does not exceed the minimum of x0+stepmax and upper and is at least the maximum of x0-stepmax and lower.
