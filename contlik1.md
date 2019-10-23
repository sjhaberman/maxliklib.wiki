## contlik1.cpp

contlik1.cpp provides the log likelihood and its gradient  for a model for *n* continous response variables *Y<sub>i</sub>*, *0&leq;i<n*, and corresponding 2 by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a continuous random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension 2.   The parameter definition is determined by the external char array choices and the external variable choice.  For each observation *i*, the parametrization in cont1.cpp is defined by choice=choices[i]. 

The function declaration is

fd1bv contlik1(vec beta)

fd1bv is a struct with elements the double precision number value, the *p*-dimensional vector grad,  and the bool variable fin with value true if the log likelihood is defined and false otherwise. The *p*-dimensional vector beta is the parameter vector &beta;. The function contlik1 requires the external array global_x with global_x[i] the 2 by *p* matrices X<sub>*i*</sub> for nonnegative integers *i<n*,  an external vector global_y with global_y(i) equal *Y<sub>i</sub>* for nonnegative integers *i<n*, an external offset vector array global_offset wtih global_offset[i] the offset vector o<sub>*i*</sub>, and a nonnegative weight vector global_w with global_w(i) the weight for *Y<sub>i</sub>* and X<sub>*i*</sub> for nonnegative integers *i<n*. If choice is 'G', the parameterization is defined as in gumbel1.cpp. If choice is 'L', the parameterization is defined as in logistic1.cpp. Otherwise, the parameterization is defined as in normal1.cpp.

The function contlik1.cpp uses the Armadillo library as well as cont1.cpp, gumbel01.cpp, gumbel1.cpp, locationscale1.cpp, logistic01.cpp, logistic1.cpp,  normal01.cpp, and normal1.cpp.
