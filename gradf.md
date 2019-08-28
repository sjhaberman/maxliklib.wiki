## gradf.cpp
gradf.cpp finds the log likelihood component, gradient, and Hessian matrix for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1* for a graded response model with parameter vector &beta; of dimension *r-1*.  The elements of &beta; should be strictly increasing.  For a specified distribution function *F*, the probability that *Y=0* is *F*(&beta;(0)), the probability that *Y=r-1* is 1-*F*(&beta;(r-2)), and the probability that *Y=y* is *F*(&beta;(y))-*F*(&beta;(y-1)) if *r>2* and *0<y<r-1*.  

The function declaration is

fd2bv gradf(int y, vec beta,function <fd2(double)> f)

The struct fd2bv has elements value, grad, hess, and fin.  Here value is the log likelihood component, grad is the gradient, hess is the Hessian matrix, and fin is a bool variable that is true for &beta; with strictly increasing elements and false otherwise. The beta in the argument is &beta;.  The function f has elements value, der1, and der2 equal, respectively, to *F*, the derivative of *F*, and the second derivative of *F*. The function gradf.cpp requires the Armadillo library.
