Welcome to the maxliklib wiki!
# Maxliklib: C++ functions for use in maximum likelihood
## Maxliklib provides a library of C++ functions for use in maximum likelihood.

`` The library builds on the Armadillo library found at http://arma.sourceforge.net.  The Armadillo library is described in a paper, " Armadillo: a template-based C++ library for linear algebra,"  by Conrad Sanderson and Ryan Curtis in 2016 in the _Journal of Open Source Software_, 1, 26.  https://doi.org/10.1007/978-3-319-96418-8_50.  All numerical variables in maxliklib have type int or double.  Compilations are made with the flag -std=c++11 for the C++11 standard library.  When a function has a line "#include<armadillo>," then compiling and linking requires use of the Armadillo library.

## The following functions are provided:
* nr.cpp is a Newton-Raphson algorithm for maximization of a real function on the real line with a continuous and negative second derivative that approaches minus infinity as the argument approaches infinity.




