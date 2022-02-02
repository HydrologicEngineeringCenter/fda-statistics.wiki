The statistics library contains logic to implement the estimation of uncertainty about graphical exceedance probability functions consistent with "HEC-FDA Flood Damage Reduction Analysis Technical Reference Uncertainty Estimates for Graphical (Non-Analytic) Frequency Curves CPD-72a," dated October 2014. 

## Graphical Functions
A graphical relationship is created using an array of exceedance probabilities, an array of flow or stage values, and an equivalent record length. At least nine exceedance probabilities that span probability space and nine flows are recommended to get good results. 

The confidence limits of the uncertainty about a graphical exceedance probability function are calculated using the Less Simple Method. The Less Simple Method relies on an asymptotically Normal approximation. The variance about a stage or flow is calculated using Equation 6 of CPD-72a. The standard error can be held constant outside a minimum and maximum exceedance probability. This is the default behavior where the standard error is held constant outside exceedance probabilities (.01,.99). 

## Interpolation 
A calculation of the uncertainty about a graphical exceedance probability function produces an array of 173 exceedance probabilities and a coinciding array of normal distributions. The 173 probabilities are those described in the HEC-FDA Version 1.4.3 Release Notes. The graphical relationship is both extrapolated and interpolated to span the probability space of the 173 probabilities. The interpolation and extrapolation takes place using standard normal deviates. 

## Monotonicity 
The coordinates of the exceedance probability function must be strictly monotonically increasing in stages or flows with decreasing exceedance probabilities. The monotonicity must hold at the minimum and maximum of the distributions. The standard error of a non-monotonically increasing stage or flow is revised to equal the standard error of the previous (smaller) stage or flow. A strictly increasing flow or stage with the standard error held constant for the next (larger) stage or flow results in a strictly increasing minimum and maximum of the distributions. 