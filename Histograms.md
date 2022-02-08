This statistics library has the functionality to use a histogram to record the frequency of observations. A histogram can be constructed using at least a bin width. A minimum and convergence criteria can also be used in the construction of a histogram. The histogram can be thought of as an empirical distribution, and has the same functionality of the other distributions in this statistics library. 

## Methods
The critical methods of a histogram --- inverse CDF and CDF --- are based on the relative frequencies of the bin values. Interpolation between bins is used to get a more accurate result than use of relative frequency alone. 

## Convergence 
Convergence works the same way in fda-statistics as in HEC-FDA Version 1.4.x except that convergence is tested at tail values rather than the mean. Please see the HEC-FDA User's Manual Appendix G for more details on how convergence works. This approach uses the same empirical measure of variance as described in the technical reference manual, equation 6. Please see the HEC-FDA Technical Reference, Section 2.1.5 for more information.

## Threadsafe Histogram 
The threadsafe histogram contains logic that makes parallel computing safe - reducing the chance of running into a race condition. 