# mattmarz94-Bayesian-Regression-Simple-Multiple-Linear-Models

Overview
In this assignment, you will work on applying Bayesian models and model selection. This includes:
* Simple and multiple linear models
* Hierarchical models
* Posterior predictive checks and calibration

Explaining some code output, visuals, and what it means through questions given to me.

1. Using the version of shot_pred(trace, shot_dist) that returns the credible intervals as well. Explaining the figure for the predictions for shot distances of 5, 15, 25, 35 and 50 feet.
   
https://drive.google.com/file/d/1GDELcFxZCaTJYBr9bd9MzyEGlRtT2kXl/view?usp=drive_link

This plot shows each distance on the x-axis (5,15,25,35,50 ft), the posterior mean of the shot-make probability as the dot, with the bar extending vertically from each dot representing the 95% credible interval. Observing the points starting on the left at 5ft we can see it's mean is 0.579, using the code to obtain the exact number, with credible interval ( the vertical bars) for that probability, which is [0.537, 0.620]. Observing the next points we can see that the pattern is monotonically decreasing, so as the shot distance increases, the estimate make probability declines, which is consistent with a negative slope in the logistic model. Looking at the numbers along with the plot, the interval widths grow modestly with distance as you can see at 5ft vs the 50ft it is slightly larger and can indicate more uncertainty about the probability when further from the basket. Also, observing the other intervals for example at 15ft the 95%CI is [0.418,0.482] comparing it to the 25 ft distance with a 95% CI of [0.282, 0.375], we can see the distance increase which supports a meaningful decline in the probability as the shot distance increases.

2. Using the version of shot_pred_multi(trace, shot_dist, close_def_dist, dribbles) that returns the credible intervals as well. Explaining the figure for the predictions for shot distance of 25 feet, closest defender distance of 5 feet and number of dribbles taken 0 and 10.
   
https://drive.google.com/file/d/14D2F3tr6K2zZmOKXSExfDo12oNneEref/view?usp=drive_link

Observing the plot with a fixed shot distance at 25ft and a 5ft defender distance, the plot shows that taking more dribbles is associated with a lower make probability. With 0 dribbles the posterior mean is 0.329 and the 95% CI is [0.278, 0.382]. With 10 dribbles the posterior mean drops to 0.238 and the 95% CI is [0.174, 0.310]. The intervals have limited overlap, which supports a real decrease in make probability as the dribbles increase. Observing this plot and it's answers we can hypothesize that the probability to make a shot will decrease if the number of dribbles increases. 

3. What I observed (with regards to model parameters) when retraining the Bayesian multiple regression with stronger priors.
   
https://drive.google.com/file/d/1lcK3D1oHZr9bLa1wqsTtBVi8i1JVV6OY/view?usp=drive_link

Retraining the model with the stronger priors leaves the parameters essentially unchanged and aligned with the frequentist estimates which are now values of intercept  0.583, shot distance  −0.065, closest defender distance 0.065, and dribbles −0.045  with CIs that closely match the frequentist confidence intervals. This shows very little shrinkage toward zero because these priors are weak relative to the information in the data, so the likelihood dominates the posterior. Observing the trace plot, the left panel's posteroior densities from different chains overlap tightly and are bell shaped and narrow, indicating stable estimates. While the right panel's iteration traces seemingly has no trends which signals good mixing and convergence. 

4. For the hierarchical model, describing the plot for the visualization of the posterior distribution for the intercept and slope for each position group, and what I observed.
   
https://drive.google.com/file/d/1W7UljbOt4jouZXKS5kqwQvQqM_ZLDqFP/view?usp=drive_link

Observing the figure we can see the posterior densities for both the intercept and the slopes for all five positions. The intercepts cluster between about 0.55 and 0.65 with substantial overlap, which indicates similar baseline make probabilities across positions at short range and modest between-group variation. This matches the hierarchical summaries where the population mean intercept is 0.613 and the group standard deviation for intercepts, sigma_alpha=0.181, is small. The slopes are negative for every position, so we can see that the make probability is decreasing with distance for all groups. The centers differ by positions indicating different sensitivity to distance. The code output given to us helps provide a better observation with the visual, and as we can see on the right side plot, the canter is most negative for the Center position at around -0.078, next is the Small Forward at -0.061, Point Guards at -0.053, Power Forwards at -0.045, and the least negative was for Shooting Guards at about -0.043. THe slope densities do overlap, but they are separated enough to suggest differences in how distance affects each role. The overlap within each panel combines with the concentraion of each group aroun the population means, mu_alpha=0.613 and mu_beta = -0.056, demonstrates partial pooling. The group estimates borrow strength from the shared population distribution and are shrunk toward the common mean, while still allowing position-specific deviations that are supported by the data. 

5. For the hierarchical model, explaining/describing the plot for the distribution of the shot make probability from 20 feet for each position and what was observed.
   
https://drive.google.com/file/d/1qWZxbGr0oATcyxSMRECoiTBTsaHg_iQT/view?usp=drive_link

Observing the KDEs we can see the full posterioor distribution of the make probability at 20ft for each position. The ordering is clearly visible with the SG and PF sshifted t the right as they have higher probabilities, PG and SF are in the middle, and C is on the left as it has the lowest probability. The distrbutions overlap, but the modes are separated enough to inidicate position-specific differences while still reflecting partial-pooling from the hierarchical prior. The widths of each curve represents posterior uncertainty at 20ft for that position.

6. What I observed when performing the posterior predictive check of the hierarchical model with regard to the histogram of the simulated data and the location of fraction F on the histogram? What does this mean for the model?
   
https://drive.google.com/file/d/197tYkESZel2QXYiJjAMXxWFlaxd85uE3/view?usp=drive_link

Observing this histogram shows the distribution of simulated make rates drawn from the model's posterior predictive. It is wide and slightly bimodal with mass centered around about .40 - .62 and there is the almost empty 'valley' like between the two peaks. The red dashed line is the observed fraction f = about .472 and falls inside the main body of this distribution near the middle of the valley and not at either extreme. The placement of the red line means that under the fitted hierarchical model an outcome like the observed rate is more typical. The posterior predictive distribution assigns probability to values  around Fm so the bayesian p-value would be near one-half rather than near zero or one. The bimodial suggests the model is capturing heterogeneity rather than forcing a single narrow rate which is consistent in the hierarchical structure. Overall the check does not indicate gross model misfit as the observed fraction of makes lands in a typical part of the simulated distribution.

7. Observing the calibration curve for the hierarchical model, but particularly focusing on any deviations of the curve from the ideal calibration (that is, the y=x line).
   
https://drive.google.com/file/d/1Tb3CZnW58DGxZVvhU8ftCJrNVtnvpDKV/view?usp=drive_link

Observing the calibration curve we can see that the curve tracks the diagonal closely across most bins, which means the hierarchical model's predicted probabilities generally match observed make frequencies. Checking out the deviations we can see that the lowest-probability bin about 0.15 that point sits below the y=x line so the model overpredicts the makes for the easiest to miss shots. While in the midrange about 0.30 - 0.55, the points lie almost on the diagonal indicating good calibration where predicted and observed rates agree. At the high probability end about 0.62, the point is above the diagonal meaning the model slightly underpredicts the makes for the best shot contexts. The pattern overall suggests near ideal calibration with minor miscalibration at the extremes due to some slight overconfidence for low predicted probabilities and the under confidence for high ones. The posterior predictive probabilities are well aligned with the empirical frequencies after binning, and the small errors at the low and high end suggest we could improve the fit by adding a few relevant features or by letting the effect of distance be mildly nonlinear  and either change may make the probabilites more accurate at those extremes.
