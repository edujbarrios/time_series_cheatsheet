# 03. ACF, PACF, and White Noise

## ACF and PACF

| Concept | Formula / definition | Use |
|---|---|---|
| Autocovariance | $\gamma_k=\operatorname{Cov}(Y_t,Y_{t-k})$ | Dependence at lag $k$. |
| Autocorrelation | $\rho_k=\frac{\gamma_k}{\gamma_0}$ | Standardized lag dependence. |
| ACF | Autocorrelation function | Helps identify MA order and seasonality. |
| PACF | Partial autocorrelation function | Helps identify AR order. |

Sample ACF:

$$
\hat{\rho}_k=
\frac{\sum_{t=k+1}^{T}(y_t-\bar{y})(y_{t-k}-\bar{y})}
{\sum_{t=1}^{T}(y_t-\bar{y})^2}
$$

Model identification patterns:

| Pattern | Suggested model |
|---|---|
| ACF decays, PACF cuts off | AR($p$). |
| ACF cuts off, PACF decays | MA($q$). |
| ACF and PACF both decay | ARMA($p,q$). |
| ACF has seasonal spikes | Seasonal structure may be present. |

## White Noise

| Type | Conditions | Key idea |
|---|---|---|
| White Noise (WN) | $E(Y_t)=0$, $Var(Y_t)=\sigma^2$, $Corr(Y_t,Y_{t-k})=0$ for $k\neq0$ | No linear dependence. |
| Strict White Noise (SWN) | $Y_t$ are iid with mean 0 and variance $\sigma^2$ | Full independence and identical distribution. |
| Gaussian White Noise (GWN) | Gaussian and uncorrelated | In Gaussian settings, no correlation implies independence. |

Implication chain:

$$
GWN \Rightarrow SWN \Rightarrow WN
$$

The reverse implications do not generally hold.

For residual diagnostics, a rough 95 percent white-noise band for the sample ACF is:

$$
\pm\frac{1.96}{\sqrt{T}}
$$
