Welcome to the Bemmaor_Zheng-Social_Media wiki!

On this site, you can find: 

 - a synthetic data set which has been created from the estimates of the Bass model for the US (plus random error): Xt = Nt/10^6 - Nt-1/10^6 + Std Normal deviate with mean 0 and SD = 0.1 where Nt is the number of unique and active MSN users in month t. 
 - the code in R that was used in the manuscript to compute the measures of forecasting accuracy of the four diffusion models + model with naive trend and model with seasonality  
 - the output of the code for the synthetic data set (.csv). Pooled medians and geometric means of the absolute percentage errors (ape's) are as follows: 
                                   Pooled median  Pooled geometric mean 
 G/SG(alpha = 0.5)                        
 Bass (alpha = 1.0)
 Shifted Gompertz (alpha = Inf)
 G/SG(alpha)
 Model with naive trend
 Model with seasonal differences  

The model with naive trend performs relatively well compared to the Bass model. This result is consistent with that obtained in the manuscript. 

 - the nonlinear least square parameter estimates of the four models for the synthetic data set (.pdf). 

Reference: Bemmaor, Albert C. and Li Zheng (2018), "The diffusion of mobile social networking: Further study,"  Working Paper, ESSEC Business School, Cergy-Pontoise.  
