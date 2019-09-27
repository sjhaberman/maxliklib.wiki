## start2pq.cpp
start2pq.cpp finds starting values for maximum-likelihood estimation for a two-parameter item-response model for binary or Poisson responses with a latent variable with a standard normal distribution and with no covariates.  It is assumed that no data are missing.

The function declaration is

startval start2pq(imat obs)

The struct startval has vec element start and bool element fin.   The starting values are returned in start and fin is true if the input data in obs are acceptable.  Otherwise fin is false.  In obs, rows correspond to different individuals and columns correspond to different items.  To each item *j* corresponds an external char variable choices[*j*] that determines the parameterization for the model.  Here  'L' corresponds to logit, 'C' corresponds to log-log, 'M' corresponds to log-linear, and 'P' corresponds to probit.  The function start2pq.cpp requires the Armadillo library, dquant.cpp, invquantal.cpp, invnorm.cpp, nr.cpp, and all functions required by nr.cpp.
