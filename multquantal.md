## multquantal.cpp
multquantal.cpp finds the log likelihood component, gradient, and Hessian matrix for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1*. Four different models are  defined by the external char variable choice.


The function declaration is

fd2 multquantal(int y, vec beta)

The struct fd2 has elements value, grad, and hess.  Here value is the log likelihood component, grad is the gradient, and hess is the Hessian matrix.  The variable y is the integer response value, and beta is the parameter vector  &beta;.  The distribution is determined by the external char variable choice.  If choice is 'L', multquantal(y,beta) is equal to cumlogit(y,beta).  If choice is 'N', multquantal(y,beta) is equal to cumcloglogprobit(y,beta).  If choice is 'C', multquantal(y,beta) is equal to cumloglog(y,beta).  If choice is 'M', then multquantal(y,beta) is multlogit(y,beta).  The function multquantal.cpp requires the Armadillo library and cumloglog.cpp, cumlogit.cpp, cumprobit.cpp, and multlogit.cpp.
