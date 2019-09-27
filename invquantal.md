## invquantal.cpp
Depending on an external char variable choice, invquantal.cpp finds the quantile function for a standard normal distribution (choice='P'), and standard logistic distribution (choice='L'), or a standard Gumbel distribution (choice='C').  If choice is 'M', then the logarithm of the argument of invquantal.cpp is returned.

The function declaration is

double invquantal(double p)

If choice is not 'M', then p is positive and less than 1.  If choice is 'M', then p is positive.  The function invquantal.cpp needs the Armadillo library, invnorm.cpp,  normf.cpp, nr.cpp, and all functions required by nr.cpp.
