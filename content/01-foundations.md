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
| Prediction interval | $[L_{t,h},U_{t,h}]$ | Range intended to contain $Y_{t+h}$ with stated coverage. |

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

## Forecast Objects

| Object | Formula | Meaning |
|---|---|---|
| Conditional mean forecast | $\hat{y}_{t+h\mid t}=E(Y_{t+h}\mid I_t)$ | Best squared-error point forecast. |
| Forecast error | $e_{t+h\mid t}=y_{t+h}-\hat{y}_{t+h\mid t}$ | Realized miss after the future value is observed. |
| Approximate prediction interval | $\hat{y}_{t+h\mid t}\pm z_{1-\alpha/2}\hat{\sigma}_h$ | Common normal-error interval with horizon-specific uncertainty. |
