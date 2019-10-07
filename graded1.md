## graded1.cpp

graded1.cpp finds the log likelihood component and gradient for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1* for a graded response model with parameter vector &beta; of dimension *r-1*.  The elements of &beta; should be strictly increasing.  For a specified distribution function *F*, the probability that *Y=0* is *F*(&beta;(0)), the probability that *Y=r-1* is 1-*F*(&beta;(r-2)), and the probability that *Y=y* is *F*(&beta;(y))-*F*(&beta;(y-1)) if *r>2* and *0<y<r-1*.  The value of *F* is determined by the external char variable choice.  For choice='G', *F* is the standard Gumbel distribution function.  For choice='L', the function *F* is the standard logistic distribution function. Otherwise, *F* is the standard normal distribution function.                  

The function declaration is

fd1bv graded1(int y, vec beta)

The struct fd1bv has elements value, grad, and fin.  Here value is the log likelihood component, grad is the gradient,  and fin is a bool variable that is true for &beta; with strictly increasing elements and false otherwise. The beta in the argument is &beta;.   The function graded1.cpp requires the Armadillo library, gradf1.cpp, gumbelf01.cpp, logisticf01.cpp, and normalf01.cpp.
