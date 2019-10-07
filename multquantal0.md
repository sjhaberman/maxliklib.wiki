## multquantal0.cpp

multquantal0.cpp finds the log likelihood component  for a polytomous random variable *Y* with nonnegative integer values no greater than *r-1* for a positive integer *r>1* for a cumulative complementary log-log, cumulative logit, cumulative probit, or multinomial logit parametrization.  In general, the probability *P(Y=y)* is positive for all nonnegative integers *y<r*, and, a parameter vector &beta; of dimension *r-1* is defined for nonnegative integers *y<r-1*.  The parameterization is determined by the external char variable choice.   

The function declaration is

double multquantal0(int y, vec beta)

The variable y is the integer response value, and beta is the parameter vector  &beta;.  If char is 'C', multquantal0(y,beta)=cumloglog0(y,beta).  If char is 'L', multquantal0(y,beta)=cumlogit0(y,beta).  If char is 'N', multquantal0(y,beta)=cumprobit0(y,beta).  If char is 'M', multquantal0(y,beta)=multlogit0(y,beta). The function multquantal0.cpp requires the Armadillo library and cumloglog0.cpp, cumlogit0.cpp, cumprobit0.cpp, and multlogit0.cpp.
