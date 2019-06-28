## logitfunct.cpp
logitfunct.cpp provides the log likelihood and its gradient and Hessian matrix for a logit model.

The function declaration is

fd2v logitfunct(vec beta)

fd2v is a struct with elements the double precision number value, the *p*-dimensional vector grad, and the *p* by *p* symmetric matrix hess. The function logitfunct requires an external struct xyz of type regvars with elements the *n* by *p* matrix x of predicting variables, the *n*-dimensional response vector y with elements at least 0 and no greater than 1, and the *n*-dimensional vector weight.  This struct must be defined by another c++ function.  The *n*-dimensional vector of logits is x\*beta.  The vector weight provides observation weights.  The matrix x should have rank *p*, and the elements of weight should be nonnegative.  In typical cases, they represent frequency counts or are intended to function as if they were frequency counts.  The elements of y may represent observed responses 0 or 1 or the fraction of responses equal to 1.

The function logitfunct.cpp uses the Armadillo library as well as wcrossprod.cpp.
