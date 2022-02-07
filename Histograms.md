This statistics library has the functionality to use a histogram to record the frequency of observations. A histogram can be constructed using at least a bin width. A minimum and convergence criteria can also be used in the construction of a histogram. The histogram can be thought of as an empirical distribution, and has the same functionality of the other distributions in this statistics library. 

## Methods
The critical methods of a histogram --- inverse CDF and CDF --- are based on the relative frequencies of the bin values. Interpolation between bins is used to get a more accurate result than use of relative frequency alone. 

## Convergence 
We need a decent description of how convergence works. 

## Threadsafe Histogram 
The threadsafe histogram contains logic that makes parallel computing safe - reducing the chance of running into a race condition. 