## quantallik0.cpp

quantallik0.cpp provides the log likelihood  for a model for nonnegative integer response variables *Y<sub>i</sub>* and predictor vectors X<sub>*i*</sub> of dimension *p* for nonnegative integers *i<n* for a model in which the conditional distribution of *Y<sub>i</sub>* given X<sub>*i*</sub> is the distribution of a nonnegative random variable with integer values with a parameter *o<sub>i</sub>*+X<sub>*i*</sub>'&beta; for the vector &beta; with dimension *p*.  The parametrization is determined as in quantal0.cpp by the external char variable choice and the external char array choices.  For observation *i*, choice is equal to choices[i].

The function declaration is

double quantallik0(vec beta)

The vector beta is the parameter vector &beta;. The function quantallik1.cpp requires an external matrix global_x of dimension *p* by *n* with column *i<n* equal to X<sub>*i*</sub>, an external integer vector global_y with global_y(i) equal to *Y<sub>i</sub>*, a vector global_offset with global_offset(i) equal to *o<sub>i</sub>*, a nonnegative external weight vector global_w with global_w(i)  the weight for *Y<sub>i</sub>* and X<sub>*i*</sub> of dimension *n*.  If the external char variable choice is 'C', the parameterization is defined as in cloglog0.cpp.  If choice is 'L', the parameteriation is defined as in logit0.cpp.  If choice is 'N', the parameterization is defined as in probit0.cpp.  If choice is 'P', the parameterization is defined as in logmean0.cpp.

The function quantallik0.cpp uses the Armadillo library as well as quantal0.cpp, cloglog0.cpp, logit0.cpp, logmean0.cpp, and probit0.cpp.
