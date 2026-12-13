Some new terms popping up to keep track of
- Stationarity: joint distribution of observations from a time series process are always equal no matter where you start (distance must be same, though)
    - Strict stationary
    - Covariance stationary: process with second moment $E(x_{t}^{2}) < inf$ is stationary of i), ii), iii)
    - Nonstationary process
- Weakly dependent: with enough t, close to independent 
- Asymptotically uncorrelated: as h-> inf then $Corr(x_{t}, x_{t+h}) = 0$
- Moving average process of order one MA(1)
- Autoregressive process of order 1
    - Stable AR(1) process
- Trend stationary process

What does it mean to be persistent?
- The likelihood that a process at an arbitrary far out time h will be the same as it is now 

Facets of random walk:
- We have little information on how to predict yt+1 so our best prdiction is yt and the expected value of the noise is 0 


Read up on E(x|...) what does the given translate to mathematicallY? 

Reminder:
- How to think comparatively across different regressions. 
    - Dimensions: size of coefficients, stat signess, R-squared
    - How do you think about evaluating what is a "better" model when negative findings could trump any given model? 
- How can things be individually insiginificant (all of them), but jointly significant? 
    - Means that they all correlate with one another (maybe another variable not observed that they all correlate with that has much stronger statistical significance)
- At some point review how to think of all these operations in terms of mat muls 
