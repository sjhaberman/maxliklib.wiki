## multquantal1.cpp

multquantal1.cpp finds the log likelihood component and gradient for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1* for a cumulative complementary log-log, cumulative logit, cumulative probit, or multinomial logit parametrization.  In general, the probability *P(Y=y)* is positive for all nonnegative integers *y<r*, and, a parameter vector &beta; of dimension *r-1* is defined for nonnegative integers *y<r-1*.  The parameterization is determined by the external char variable choice.   

The function declaration is

fd1v multquantal1(int y, vec beta)

The struct fd1v has elements value and grad.  Here value is the log likelihood component, and grad is the gradient.  The variable y is the integer response value, and beta is the parameter vector  &beta;.  If char is 'C', multquantal1(y,beta)=cumloglog1(y,beta).  If char is 'L', multquantal1(y,beta)=cumlogit1(y,beta).  If char is 'N', multquantal1(y,beta)=cumprobit1(y,beta).  If char is 'M', multquantal1(y,beta)=multlogit1(y,beta). The function multquantal1.cpp requires the Armadillo library and cumloglog1.cpp, cumlogit1.cpp, cumprobit1.cpp, and multlogit1.cpp.
