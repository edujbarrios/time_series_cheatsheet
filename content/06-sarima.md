# 06. SARIMA

SARIMA adds seasonal structure to ARIMA.

$$
\operatorname{SARIMA}(p,d,q)\times(P,D,Q)_s
$$

General lag-operator form:

$$
\Phi_P(L^s)\phi_p(L)(1-L)^d(1-L^s)^DY_t
=\Theta_Q(L^s)\theta_q(L)\varepsilon_t
$$

| Parameter | Meaning |
|---|---|
| $p,d,q$ | Non-seasonal AR, differencing, and MA orders. |
| $P,D,Q$ | Seasonal AR, differencing, and MA orders. |
| $s$ | Seasonal period. |

Common seasonal periods:

| Data frequency | Common $s$ |
|---|---|
| Monthly with yearly pattern | 12 |
| Quarterly with yearly pattern | 4 |
| Daily with weekly pattern | 7 |
| Hourly with daily pattern | 24 |

Seasonal identification:

| Pattern | Interpretation |
|---|---|
| PACF spikes at $s,2s,\ldots$ | Possible seasonal AR order $P$. |
| ACF spikes at $s,2s,\ldots$ | Possible seasonal MA order $Q$. |
| Strong seasonal pattern in levels | May require $D=1$. |

Example:

$$
\operatorname{SARIMA}(1,0,1)\times(0,1,1)_{12}
$$

This means AR(1), no regular differencing, MA(1), seasonal differencing 1, seasonal MA(1), and monthly annual seasonality.
