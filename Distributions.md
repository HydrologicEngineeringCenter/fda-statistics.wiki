The statistics library provides the ability to construct continuous distributions to support Monte Carlo analysis. A continuous distribution provides the ability to perform four basic functions:
* Cumulative Density Function (CDF)
* Probability Density Function (PDF)
* Inverse Cumulative Density Function (InverseCDF)
* Fit

### CDF
Provides the probability of a being greater than or equal to a provided value (non-exceedence probability). Produces values between 0 and 1.

### PDF
Provides the probability of a being equal to a provided value, this effectively represents the slope (or derivative) of the CDF at the value provided.

### InverseCDF
Provides the value produced off of the CDF that will not be equaled or exceeded for a given probability (non-exceedence probability). This is the workhorse of the Monte Carlo method. 

### Fit
When provided a sample dataset, the Fit method will use method of moments to calculate summary statistics of the dataset that parameterize the given distribution. This is leveraged heavily to perform an analytical bootstrap.

## Deterministic
A distribution that gives a constant value for all probability range.
|parameter name|description|notes|
|--|--|--|
|value| the value of the distribution| must be less than or equal to max|

## Uniform
A distribution bounded by a min and a max value 


|parameter name|description|notes|
|--|--|--|
|min| the min of the distribution| must be less than or equal to max|
|max| the max of the distribution| must be greater than or equal to min|

|function|formulation|
|--|--|
|PDF|![equation](http://www.sciweavers.org/tex2img.php?eq=%20f%28x%7Ca%2Cb%29%3D%5Cfrac%7B1%7D%7Bb-a%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)|
|InverseCDF|![equation](http://www.sciweavers.org/tex2img.php?eq=%20%20f%27%20%28p%7Cmin%2Cmax%29%3D%20min%20%2B%20p%2A%28max%20-%20min%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)|


## Triangular
A distribution bounded by a min and a max with a most likely value.

|parameter name|description|notes|
|--|--|--|
|min| the min of the distribution| must be less than or equal to max|
|most likely| the most likely value of the distribution|must be less than or equal to max, and greater than or equal to min|
|max| the max of the distribution| must be greater than or equal to min|

## Normal
https://www.researchgate.net/publication/46462650_A_New_Approximation_to_the_Normal_Distribution_Quantile_Function
|parameter name|description|notes|
|--|--|--|
|mean| the mean of the distribution| n/a|
|standard deviation| the standard deviation of the distribution| warnings if standard deviation is zero.|

## LogNormal
returns the log of the standard normal shifted by the mean and scaled by the standard deviation. standard deviation must be greater than 0.
|parameter name|description|notes|
|--|--|--|
|mean| the mean of the distribution| n/a|
|standard deviation| the standard deviation of the distribution| must be greater than zero|

## LogPearsonIII
https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/WR008i005p01251

|parameter name|description|notes|
|--|--|--|
|mean| the mean of the distribution| must be less than or equal to 5|
|standard deviation| the standard deviation of the distribution| must be greater than zero and less than 3|
|skew| the skew of the distribution| must be between -3 and 3|