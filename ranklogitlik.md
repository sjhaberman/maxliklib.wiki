## ranklogitlik.cpp
ranklogitlik.cpp provides the log likelihood and its gradient and Hessian matrix for the response vectors Y<sub>*i*</sub> of dimension <i>r<sub>i</sub>-1>0</i> and the <i>r<sub>i</sub>-1</i> by *p*  predictor matrices X<sub>*i*</sub> for nonnegative integers *i<n* and for the positive integer *p*. For some vector &beta; of dimension *p*, X<sub>i</sub>&beta; is the parameter vector for the conditional distributionthat are random permutations of the integers 0 to *r* for response variables that satisfy the model described in ranklogit.cpp given These predictor vectors.

The function declaration is

fd2v ranklogitlik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The vector beta is the parameter vector &beta;. The function ranklogitlik requires an external array global_x of *n* matrices with *p* columns, an external array global_y of *n* integer vectors y of dimension *p*, and a nonnegative weight vector global_w of dimension *n*.  These variables must be defined by another c++ function.  The  observation parameters for a nonnegative integer i less than the number of observations is global_x[i]\*beta.  The vector global_w provides observation weights.

The function ranklogitlik.cpp uses the Armadillo library as well as ranklogit.cpp.
