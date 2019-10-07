## multlogit1.cpp

The function multlogit1.cpp finds the log likelihood component and associated gradient  matrix for the multinomial logit parameterization for a nonnegative integer-valued random variable *Y* with values from 0 to *r-1*, *r* an integer greater than 1, such that the probability *P(Y=y)* that *Y=y* is positive for nonnegative integers *y<r*.  The parameter vector &beta; is the vector of dimension *r-1* such that the ratio *P(Y=y)/P(Y=0)* is &exp(&beta;y-1)) for positive integers *y<r*.

The function declaration is

fd1v multlogit(int y, vec beta)

The struct fd1v has elements value and grad.  Here for a response equal to the nonnegative integer *y<r*, value is the log likelihood component at &beta;, and grad is the corresponding component gradient .  The function uses the Armadillo library.
