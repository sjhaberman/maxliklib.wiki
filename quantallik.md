## quantallik.cpp
quantallik.cpp provides the log likelihood and its gradient and Hessian matrix for a model for nonnegative integer response variables *Y<sub>i</sub>* and predictor vectors X<sub>*i*</sub> of dimension *p* for nonnegative integers *i<n* for a model in which the conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is the distribution of a nonnegative random variable with integer values with a parameter *o<sub>i</sub>*+X<sub>*i*</sub>'&beta; for the vector &beta; with dimension *p*.  The parametrization is determined as in quantal.cpp by the external char variable choice and the external char array choices.  For observation *i*, choice is equal to choices[i].

The function declaration is

fd2v quantallik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The vector beta is the parameter vector &beta;. The function quantallik.cpp requires an external matrix global_x of dimension *p* by *n* with column *i<n* equal to X<sub>*i*</sub>, an external integer vector global_y with global_y(i) equal to *Y<sub>i</sub>*, a vector global_offset with global_offset(i) equal to *o<sub>i</sub>*, a nonnegative external weight vector global_w with global_w(i)  the weight for *Y<sub>i</sub>* and X<sub>*i*</sub> of dimension *n*.  If the external char variable choice is 'C', the parameterization is defined as in cloglog.cpp.  If choice is 'L', the parameteriation is defined as in logit.cpp.  If choice is 'N', the parameterization is defined as in probit.cpp.  If choice is 'P', the parameterization is defined as in logmean.cpp.

The function quantallik.cpp uses the Armadillo library as well as quantal.cpp, cloglog.cpp, logit.cpp, logmean.cpp, and probit.cpp.
