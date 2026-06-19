# 09. ARCH and GARCH

ARCH/GARCH models focus on conditional variance, not primarily on the conditional mean.

Key idea: returns may be nearly uncorrelated while squared returns remain autocorrelated.

| Situation | Interpretation |
|---|---|
| Residuals have no autocorrelation | Mean may be hard to predict. |
| Squared residuals have autocorrelation | Volatility may be predictable. |
| Large moves cluster | Volatility clustering. |

Log returns:

$$
r_t=\Delta\log(P_t)=\log(P_t)-\log(P_{t-1})
$$

## ARCH(q)

$$
\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2
$$

## GARCH(p,q)

$$
\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2+\sum_{j=1}^{p}\beta_j\sigma_{t-j}^2
$$

GARCH(1,1):

$$
\sigma_t^2=\omega+\alpha\varepsilon_{t-1}^2+\beta\sigma_{t-1}^2
$$

Usual covariance-stationarity condition:

$$
\alpha+\beta<1
$$

Long-run variance for stationary GARCH(1,1):

$$
E(\sigma_t^2)=\frac{\omega}{1-\alpha-\beta}
$$

Model the mean first, then fit ARCH/GARCH to residuals or returns. Always inspect standardized residuals and squared standardized residuals after fitting.
