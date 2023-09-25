# Book-Chapter-Codes
Dimension Reduction using PCA, PLS, AS, gKDR, gKDR-i, and gKDR-v


\textbf{Description}

In this paper, the focus is to employ the methods (PCA, PLS, AS, gKDR, gKDR-i, and gKDR-v) to find a new set of inputs to fit Gaussian process regression. We employed two phases to the analysis: the dimension reduction stage of each method and the Gaussian Process Regression(GPR) fit based on the reduced inputs.


\textbf{First Stage}

 We used the said methods to estimate the projection matrix $B_d$ to obtain a new set of $d-$ predictors, $Z = X_m B_d$ to fit a predictive model. Since each method has its way of constructing the low-dimensional approximations to the simulators, we will proceed to find the Frobenius norm to evaluate the discrepancy between the estimated projection matrix  $B_d$ and the true projector $B_0$ which is the key idea of the study.


\textbf{Second Stage}

For the second phase, we used the reduced inputs to fit our GPR. The same training set is utilized to fit the model and employ the test set to make predictions. We measured the predictive performance using root mean square error prediction (RMSEP).


\textbf{Reference}

K. Fukumizu and C.Leng (2013) Gradient-based kernel dimension reduction for regression. Journal of the American Statistical Association, to appear. 
