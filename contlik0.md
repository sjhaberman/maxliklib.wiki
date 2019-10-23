## contlik0.cpp

contlik0.cpp provides the log likelihood   for a model for *n* continous response variables *Y<sub>i</sub>*, *0&leq;i<n*, and corresponding 2 by *p* predictor matrices X<sub>*i*</sub>, where *p* is a positive integer.  The conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is that of a continuous random variable with a parameter o<sub>*i*</sub>+X<sub>*i*</sub>&beta; for an unknown  vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension 2.    The parameter definition is determined by the external char array choices and the external variable choice. For each observation *i*, the parametrization in cont0.cpp is defined by choice=choices[i]. 

The function declaration is

fd0bv contlik0(vec beta)

fd0bv is a struct with elements the double precision number value and the bool variable fin with value true if the log likelihood is defined and false otherwise. The *p*-dimensional vector beta is the parameter vector &beta;. The function contlik0 requires the external array global_x with global_x[i] the 2 by *p* matrices X<sub>*i*</sub> for nonnegative integers *i<n*,  an external vector global_y with global_y(i) equal *Y<sub>i</sub>* for nonnegative integers *i<n*, an external offset vector array global_offset wtih global_offset[i] the offset vector o<sub>*i*</sub>, and a nonnegative weight vector global_w with global_w(i) the weight for *Y<sub>i</sub>* and X<sub>*i*</sub> for nonnegative integers *i<n*. If choice is 'G', the parameterization is defined as in gumbel0.cpp. If choice is 'L', the parameterization is defined as in logistic0.cpp. Otherwise, the parameterization is defined as in normal0.cpp.

The function contlik0.cpp uses the Armadillo library as well as cont0.cpp, gumbel00.cpp, gumbel0.cpp, locationscale0.cpp, logistic00.cpp, logistic0.cpp,  normal00.cpp, and normal0.cpp.
