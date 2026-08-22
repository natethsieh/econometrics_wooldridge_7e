Questions
- Need to review: 
    - What are the functional differences between t-distribution, chi-square distribution, F distribution, and Z-distribution? What do they look like, how are they related, and what are they used for / to describe?


# Claude Synthesized Notes

## 1. What heteroskedasticity changes

Heteroskedasticity means that the conditional variance of the error is not constant:

$$\operatorname{Var}(u\mid X)=\sigma^2 h(X)$$

Under the usual exogeneity assumption, heteroskedasticity does **not** by itself make OLS coefficient estimates biased or inconsistent. The problem is that the usual homoskedastic variance formula is no longer correct. Consequently, the usual standard errors, t tests, F tests, and confidence intervals can be unreliable.

The Gauss-Markov consequence is about efficiency: with heteroskedasticity, OLS is generally no longer BLUE. It remains linear and unbiased under the standard assumptions, but another estimator may have a smaller variance.

## 2. Robust inference

Heteroskedasticity-robust standard errors replace the homoskedastic variance formula with a sandwich estimator. For OLS, the population idea is:

$$
\operatorname{Var}(\hat{\beta}\mid X)
\approx
(X'X)^{-1}X'\Omega X(X'X)^{-1},
$$

where $\Omega$ contains the observation-specific error variances. Since the true errors are unobserved, the squared residuals are used to estimate the middle, or "meat," matrix.

Robust standard errors leave the OLS coefficient estimates unchanged. They change the estimated uncertainty around those coefficients. They are useful when heteroskedasticity is present but no sufficiently reliable variance model is available.

## 3. Testing for heteroskedasticity

The general auxiliary-regression strategy is:

1. Estimate the original equation by OLS and obtain residuals $\hat{u}_i$.
2. Regress $\hat{u}_i^2$ on variables that might explain the error variance.
3. Test whether those explanatory variables are jointly significant.

### Breusch-Pagan test

The Breusch-Pagan test models the variance as depending linearly on selected regressors. The auxiliary regression is typically:

$$\hat{u}_i^2=\delta_0+\delta_1z_{1i}+\cdots+\delta_mz_{mi}+v_i.$$

The null hypothesis is that the coefficients on the $z$ variables are jointly zero. Under the null, the proposed variables do not explain systematic differences in the error variance. The test can be reported using an LM statistic or an equivalent F version.

### White test

The full White test expands the auxiliary regression to include the original regressors, their squares, and their pairwise interactions. It allows a more flexible relationship between the regressors and the variance, but it can use many degrees of freedom.

A special-case White test uses a compact proxy for the fitted conditional mean, such as:

$$\hat{u}_i^2=\delta_0+\delta_1\hat{y}_i+\delta_2\hat{y}_i^2+v_i.$$

This is less expansive than the full White test and more flexible than a simple linear variance specification.

The residuals from the **original regression** are orthogonal to the original regressors. Therefore, regressing $\hat{u}$ itself on those same regressors produces an $R^2$ of zero, apart from numerical precision. Heteroskedasticity tests instead regress $\hat{u}^2$, because the question concerns the variance, not the linear mean of the error.

## 4. WLS and the variance function

Weighted least squares gives observations different influence according to their error variance. If:

$$\operatorname{Var}(u_i\mid X_i)=\sigma^2h_i,$$

then the ideal WLS weight is proportional to:

$$w_i=\frac{1}{h_i}.$$

Observations with larger error variance receive smaller weights because they contain less precise information about the conditional mean. When the variance function is correctly specified, WLS can be more efficient than OLS and can have smaller standard errors.

In practice, $h_i$ is usually unknown. It is estimated from an auxiliary regression, making the procedure feasible WLS or FGLS. For example, one may estimate:

$$\log(\hat{u}_i^2)=\hat{g}_i,$$

then set:

$$\hat{h}_i=\exp(\hat{g}_i),\qquad w_i=\frac{1}{\hat{h}_i}.$$

## 5. What "more precise" means

A coefficient estimate is more precise when it has a smaller standard error, or equivalently less sampling variability. More precise estimates generally produce narrower confidence intervals and can produce larger absolute t statistics.

Precision is different from goodness of fit. A higher $R^2$ or adjusted $R^2$ means the model explains more variation in the dependent variable; it does not necessarily mean that the coefficient estimates are more precise. WLS can have a lower, similar, or higher $R^2$ than OLS while still producing more precise estimates of particular coefficients.

## 6. WLS standard errors under variance-function misspecification

The default standard errors printed by `summary(wls_model)` assume that the weights have successfully removed the heteroskedasticity. In other words, they treat the weighted errors as homoskedastic.

The variance function is **misspecified** when the chosen model for $h_i$ is wrong or incomplete. For example, the true variance may depend on a nonlinear term or an omitted variable even though the auxiliary regression used to construct the weights does not include it. In that case, the WLS point estimates may still be useful, but the default WLS standard errors can be incorrect.

To allow for this possibility, use heteroskedasticity-robust standard errors on the WLS fit:

```r
coeftest(wls_model, vcov = vcovHC(wls_model, type = "HC1"))
```

These are often called robust WLS, sandwich WLS, or heteroskedasticity-robust standard errors for WLS. They do **not** mean the ordinary, non-robust WLS standard errors. They retain the WLS coefficient estimates while allowing the weighted residuals to remain heteroskedastic.

The practical comparison is therefore:

```r
summary(wls_model)                                      # default WLS SEs
coeftest(wls_model, vcov = vcovHC(wls_model, type = "HC1")) # robust WLS SEs
```

## 7. Interaction terms and centering

An interaction term allows the effect of one variable to depend on another. For example:

$$y=\beta_0+\beta_1x+\beta_2d+\beta_3(dx)+u.$$

The marginal effect of $d$ is:

$$\frac{\partial y}{\partial d}=\beta_2+\beta_3x.$$

Thus, $\beta_2$ is the effect of $d$ when $x=0$, while $\beta_3$ describes how the effect of $d$ changes as $x$ increases by one unit. If $x=0$ is not meaningful or is far outside the data, $\beta_2$ may not be substantively interesting by itself.

Centering $x$ changes the reference point without changing fitted values or the underlying interaction relationship. With $d(x-c)$, the coefficient on $d$ is the effect of $d$ when $x=c$. Choosing $c$ near the sample mean makes the main effect easier to interpret.

## 8. Distribution reminders

- The **normal/Z distribution** is used for standardized statistics when the population variance is known or in large-sample approximations.
- The **t distribution** is used for studentized coefficients, especially in finite samples when the error variance is estimated. It has heavier tails than the normal distribution.
- The **chi-square distribution** commonly describes sums of squared standardized quantities and is used for LM tests and variance-related statistics.
- The **F distribution** is a ratio of scaled chi-square variables. It is used for joint significance tests and F versions of heteroskedasticity tests.

An LM statistic often has the large-sample form $nR^2$ from an auxiliary regression. Under the null hypothesis, it is approximately chi-square distributed with degrees of freedom equal to the number of restrictions tested.
    - LM-statistic?
- What does it mean "standard errors that allow misspecification of the variance function"? 
- What is your mental model of an interaction term with first and second order terms?

Notes 
- Interesting, heteroskedasticity does not create bias. So why is it a Gauss Markov assumption? Because it invalidates the t-test and F-test. Because it affects the *variance* and the standard errors
- You can make your estimates and test results robust to heteroskedasticity through a variety of technical avenues (foe example, Wooldridge approved methodology for SEs is to make a degrees-of-freedom adjustment)
- It is possible to obtain a *better* estimator than OLS when form of heteroskedsticity is known. No longer the BLUE
    - Woh, tell me more...
- A test for heteroskedasticity is the Breusch-Pagan Test, which is basically broken up into three steps: 1) run a standard OLS regression, 2) regress the residuals against the dependent variable, and 3) get a p-value (t, F, or LM, depending on degrees of freedom) that will tell you if the errors can be predicted and therefore are not constant, and thus heteroskedasticity exists.. nice
- An important estimator in regression analysis is the "Sandwich" estimator, because of how transforms are sandwiched. Explicitly:

$$\text{Var}(\hat{\beta}) = (X^T X)^{-1} (X^T \Omega X) (X^T X)^{-1}$$

This is to derive the heteroskedasticity robust standard errors. Epic. 
- The residuals, when regressed back onto the independent variables will be all 0, with an R-squared of 0. The purpose of the OLS is to "strip out" every last bit of linear relationship, and so the residual vector will be perfectly perpendicular to the X. 
- Special case of the White Test is aux_model <- lm(u^2 ~ y + y^2) as a light middle ground between the full White test (which is very expansive and tests for variance that depends on the regressors through either 1) linear terms 2) squared terms, or 3) pairwise interaction terms) and the Breusch Pagan (which is a limited as it only tests for linear relationship with heteroskedasticity).
- The core purpose of using WLS is that you use some known structure of heteroskedasticity (via full White, or special case White, or Breusch Pagan... so far) to give less signal to noiser terms and derive a new set of estimates. 
- A more "precise" model is one that has smaller standard errors, not necessarily one with a higher R-squared. Smaller standard errors gives tighter confidence intervals and as a result more meaningful hypothesis tests. 


