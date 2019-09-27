## dquant.cpp
dquant.cpp finds the adjustment based on eigenvectors of the correlation matrix of the item scores to obtain starting values for slope estimates in the two-parameter item-response model with a standard normal latent variable and no covariates.  The starting values are appropriate for responses thag, given the latent variable, satisfy logit, probit, complementary log-log, or log-linear parameterizations defined as in quantal.cpp.


The function declaration is

double dquant(double p, double beta)

The argument p is a marginal mean, and beta is the corresponding value for the parameterization defined by the external char variable choice,  If choice is 'L', a logit parameterization is used.  If choice is 'P', a probit parameterization applies.  If choice is 'C', a complementary log-log parameterization is employed.  **  If choice is 'M', then a log-linear parameterization applies.  In the first three cases, the response only has values 0 and 1.  In the last case, the response is a Poisson random variable given the latent parameter.  The function dquant.cpp requires the Armadillo library.
