# 01. Foundations and Notation

A time series is a sequence of observations ordered by time.

| Concept | Notation / formula | Meaning |
|---|---|---|
| Time series | $\{y_t\}$ | Observed values ordered in time. |
| Stochastic process | $\{Y_t\}=\{Y_1,Y_2,\ldots,Y_T\}$ | Random variables indexed by time. |
| Observation | $y_t$ | Realized value of $Y_t$. |
| Future value | $Y_{t+h}$ | Future random variable to forecast. |
| Horizon | $h$ | Number of future periods. |
| Information set | $I_t=\{y_1,y_2,\ldots,y_t\}$ | Data available up to time $t$. |
| Point forecast | $f_{t,h}$ | Predicted value for $Y_{t+h}$. |
| Forecast error | $e_{t,h}=y_{t+h}-f_{t,h}$ | Actual minus predicted. |

## Core Notation

| Symbol | Meaning |
|---|---|
| $c,\mu$ | Constant, intercept, or mean. |
| $\phi_i$ | Autoregressive coefficient. |
| $\theta_j$ | Moving-average coefficient. |
| $\varepsilon_t$ | Innovation or random error. |
| $L$ | Lag operator, where $LY_t=Y_{t-1}$. |
| $d,D$ | Non-seasonal and seasonal differencing orders. |
| $P,Q$ | Seasonal AR and MA orders. |
| $s$ | Seasonal period. |
| $\beta^\top X_t$ | Contribution from exogenous regressors. |

