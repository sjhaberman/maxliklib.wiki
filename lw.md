## lw.cpp
lw.cpp finds the probability mass function of the sum of mutually independent Bernoulli random variables by use of the algorithm of Frederic Lord and Marilyn Wingersky in the 1984 paper, ``Comparison of IRT true-score and equipercentile observed score 'equatings''' from _Applied Psychological Measurement_, 8, 453-461. https://doi.org/10.1177/014662168400800409. 


The function declaration is

vec lw(vec p)

The vector p has dimension *n* and has elements that are between 0 and 1.  The probability mass function is for a sum *Y* of *n* mutually independent Bernoulli random variables *X*<sub>*i*</sub> with expectations p(i) for 0&leq; *i*<*n*.  The function lw.cpp returns a vector of dimension *n+1* with element *i* equal to the probability that *Y* is equal to *i*. The Armadillo library is used.
