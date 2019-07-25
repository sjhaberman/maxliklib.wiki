## ranklogit.cpp
ranklogit.cpp finds the log likelihood component, gradient, and Hessian matrix for a random permutation vector Y of dimension *r* on the integers 0 to *r-1* for a positive integer *r>1*.
The model here is an alternative parametrization of a model described in a paper by H. Stern in 1990 in *The Journal of the American Statistical Association*, volume 85, pages 558-564.  The digital object identifier is 10.2307/2289798. The vector Y is in the set &Pi;(r) of *r*-dimensional vectors y with nonnegative distinct integer elements <i>y<sub>i</sub></i> no greater than *r-1*.  The parameter vector &beta; has dimension *r-1*.   The probability *P(Y<sub>0</sub>=y)* that *Y<sub>0</sub>=y* is positive for nonnegative integers *y<r*, and exp(&beta;<sub>*y*</sub>)=*P(Y<sub>0</sub>=y+1)/P(Y<sub>0</sub>=0)* for nonnegative integers *y<r-1*. If *i* is a positive integer less than *r-2*, let *y<sub>h</sub>*, *0&leq; h<i*, be distinct nonnegative integers less than *r*, and let *y* and *z* be distinct nonnegative integers less than <i>r</i> that are unequal to any of the <i>y<sub>h</sub></i>. Then  <i>P(Y<sub>0</sub>=y)/P(Y<sub>0</sub>=z)</i> is the ratio of the probability that <i>Y<sub>i</sub>=y</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i> and the probability that <i>Y<sub>i</sub>=z</i> and <i>Y<sub>h</sub>=y<sub>h</sub></i> for <i>0&leq;h<i</i>.

The function declaration is

fd2v ranklogit(ivec y, vec beta)

The struct fd2v has elements value, grad, and hess.  Here value is the log likelihood component, grad is the gradient, and hess is the Hessian matrix.  The variable y is in &Pi;(*r*), and beta is the parameter vector  &beta;.   The function ranklogit.cpp requires the Armadillo library.
