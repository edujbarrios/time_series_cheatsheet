# 07. Regression, ARIMAX, and Cointegration

Basic regression:

$$
y_t=\alpha+\beta x_t+e_t
$$

| Case | Recommended action |
|---|---|
| $e_t$ is white noise | Regression may be adequate. |
| $e_t$ is non-stationary | Difference variables or reconsider specification. |
| $e_t$ is stationary but autocorrelated | Model errors with ARMA/ARIMA. |
| External predictors are available | Use ARIMAX/SARIMAX with `exog`. |

## ARIMAX

ARIMAX extends ARIMA with external variables. It is useful when future values of those regressors are known, planned, or forecast separately.

$$
ARIMAX = ARIMA + \text{exogenous variables}
$$

## Cointegration

Two non-stationary series are cointegrated if a linear combination of them is stationary. In regression terms, if residuals are stationary, the variables may share a long-run equilibrium.

## Multicollinearity and VIF

For exogenous variables $X_i$, the Variance Inflation Factor is:

$$
VIF_i=\frac{1}{1-R_i^2}
$$

| VIF | Interpretation |
|---|---|
| 1 | No multicollinearity. |
| 1 to 5 | Usually acceptable/moderate. |
| Above 5 or 10 | Potentially severe multicollinearity. |

