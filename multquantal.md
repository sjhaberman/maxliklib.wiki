## multquantal.cpp
multquantal.cpp finds the log likelihood component, gradient, and Hessian matrix for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1* for a cumulative complementary log-log, cumulative logit, cumulative probit, or multinomial logit parametrization.  In general, the probability *P(Y=y)* is positive for all nonnegative integers *y<r*, and, a parameter vector &beta; of dimension *r-1* is defined for nonnegative integers *y<r-1*.  The parameterization is determined by the external char variable choice.   

The function declaration is

fd2v multquantal(int y, vec beta)

The struct fd2v has elements value, grad, and hess.  Here value is the log likelihood component, grad is the gradient, and hess is the Hessian matrix.  The variable y is the integer response value, and beta is the parameter vector  &beta;.  If char is 'C', multquantal(y,beta)=cumloglog(y,beta).  If char is 'L', multquantal(y,beta)=cumlogit(y,beta).  If char is 'N', multquantal(y,beta)=cumprobit(y,beta).  If char is 'M', multquantal(y,beta)=multlogit(y,beta). The function multquantal.cpp requires the Armadillo library and cumloglog.cpp, cumlogit.cpp, cumprobit.cpp, and multlogit.cpp.
