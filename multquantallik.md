## multquantallik.cpp
multquantallik.cpp provides the log likelihood and its gradient and Hessian matrix for a model for *n* nonnegative integer response variables *Y<sub>i</sub>*, *0&leq;i<n*, with values less than the positive integer *r<sub>i</sub>* and corresponding *r<sub>i</sub>-1* by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a nonnegative integer random variable with values less than *r<sub>i</sub>* with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension *r<sub>i</sub>-1*.  The parameter definition is determined by the external char variable choice.  

The function declaration is

fd2v multquantallik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The *p*-dimensional vector beta is the parameter vector &beta;. The function multquantallik requires an external arrays global_x with global_x[i] the *r_<sub>i</sub>-1* by *p* matrices X<sub>*i*</sub> for nonnegative integers *i<n*,  an external integer vector global_y with global_y(i) equal *Y<sub>i</sub>* for nonnegative integers *i<n*, an external array global_offset with global_offset[i] the vector o<sub>*i*</sub> for nonnegative integers *i<n*, and a nonnegative weight vector global_w with global_w(i) the weight for *Y<sub>i</sub>* and X<sub>*i*</sub> for nonnegative integers *i<n*. If choice is 'C', the parameterization is defined as in cumloglog.cpp. If choice is 'L', the parameterization is defined as in cumlogit.  If choice is 'N', the parameterization is defined as in cumprobit.cpp.  If choice is 'M', the parameterization is defined as in multlogit.cpp.

The function multquantallik.cpp uses the Armadillo library as well as multquantal.cpp, cumloglog.cpp, cumlogit.cpp,  and cumprobit.cpp.
