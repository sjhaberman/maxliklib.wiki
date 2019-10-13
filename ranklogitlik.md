## ranklogitlik.cpp
ranklogitlik.cpp provides the log likelihood and its gradient and Hessian matrix for the response vectors Y<sub>*i*</sub> in &Pi;(*r<sub>i</sub>*) of dimension <i>r<sub>i</sub>-1>0</i> and the <i>r<sub>i</sub>-1</i> by *p*  predictor matrices X<sub>*i*</sub> for nonnegative integers *i<n* and for the positive integer *p*. For some vector &beta; of dimension *p*, o<sub>*i*</sub>+X<sub>*i*</sub>&beta; is the parameter vector for the conditional distribution of a random vector in &Pi;(*r*) that has the parameterization and distribution defined  in ranklogit.cpp for an unknown vector &beta; of dimension *p* and a known vector o<sub>*i*</sub> of dimension <i>r<sub>i</sub>-1</i>.

The function declaration is

fd2v ranklogitlik(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The vector beta is the parameter vector &beta;. The function ranklogitlik.cpp requires an external array global_x with element global_x[i] equal to X<sub>*i*</sub> for nonnegative integers *i<n*, an external array global_y of integer vectors with global_y(i) equal to Y<sub>*i*</sub> for nonnegative integers *i<n*, an external array global_offset with global_offset[i] equal o<sub>*i*</sub> for nonnegative integers *i<n*, and a nonnegative weight vector global_w with element global_w(i) a weight function for *Y<sub>i</sub>* and X<sub>*i*</sub> for nonnegative integers *i<n*.

The function ranklogitlik.cpp uses the Armadillo library as well as ranklogit.cpp.
