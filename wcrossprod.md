## wcrossprod.cpp
The function wcrossprod.cpp is used to compute weighted cross-product matrices.

The function declaration for wcrossprod.cpp is

 mat wcrossproduct(mat x, vec w)

 The input variables are a *n* by *p* matrix x and an *n*-dimensional vector w.  The output is the *p* by *p* matrix x'Wx, where x' is the transpose of x and W is the diagonal matrix with diagonal elements w. In the notation of Armadillo, which is used by wcrossprod.cpp, W=diagmat(w).  The algorithm used is somewhat more efficient and uses less memory than use of the Armadillo expression trans(x)\*diagmat(w)\*x.
