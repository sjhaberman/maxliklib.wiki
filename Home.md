Welcome to the maxliklib wiki!
# Maxliklib: C++ functions for use in maximum likelihood
Maxliklib provides a library of C++ functions for use in maximum likelihood.  The library builds on the Armadillo library found at http://arma.sourceforge.net.  The Armadillo library is described in a paper, " Armadillo: a template-based C++ library for linear algebra,"  by Conrad Sanderson and Ryan Curtis in 2016 in the _Journal of Open Source Software_, 1, 26.  https://doi.org/10.1007/978-3-319-96418-8_50.  All numerical variables in maxliklib have type int or double.  Compilation flags depend on the specific operating system, C++ compiler, and location of the Armadillo installation.  When a function has a line "#include<armadillo>," then compiling and linking requires use of the Armadillo library.

### Functions related to the Newton-Raphson algorithm:
* nr.cpp is a Newton-Raphson algorithm for maximization of a real function f.value on the real line with a continuous and negative second derivative such that f.value(x) approaches -&infin; as |x| approaches &infin;.  Some modifications of the algorithm are made to ensure stability.
* nrs.cpp is similar to nr.cpp; however, it is not required that the second continuous derivative be negative.  It still is required that a single critical point exists and f.value(x) approaches -&infin; as |x| approaches &infin;.  Some modifications of the Newton-Raphson algorithm are made to ensure stability.
* nrv.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin;.  Modifications of the Newton-Raphson algorithm are used to ensure stability.
* nrvs.cpp is a Newton-Raphson algorithm for maximization of a twice continuously-differentiable real function f.value on a *p*-dimensional vector space such that f.value(x) approaches -&infin; as the maximum norm |x| of the *p*-dimensional vector x approaches &infin; and such that f.value has only one critical point.  Modifications of the Newton-Raphson algorithm are used to ensure stability.

### Functions for Various Generalized Linear Models
* wcrossprod.cpp is a utility for production of a weighted sum of cross-products.
