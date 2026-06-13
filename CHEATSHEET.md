# Complete Time Series Cheatsheet

Created by Eduardo J. Barrios and contributors.

## 1. Core Concepts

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

## 2. Components

| Component | Meaning | Key idea |
|---|---|---|
| Trend | Long-run movement. | Can rise, fall, or remain stable. |
| Cycle | Fluctuations without fixed period. | Often linked to business or structural cycles. |
| Seasonality | Repeating pattern with fixed period. | Daily, weekly, monthly, yearly, etc. |
| Noise | Irregular unexplained variation. | No clear deterministic pattern. |

## 3. Stationarity

A weakly stationary process has stable first and second moments over time.

| Property | Formula | Meaning |
|---|---|---|
| Constant mean | $E(Y_t)=\mu$ | Mean does not depend on $t$. |
| Constant variance | $Var(Y_t)=\sigma^2<\infty$ | Spread does not change over time. |
| Stable autocovariance | $Cov(Y_t,Y_{t-k})=\gamma_k$ | Depends on lag $k$, not calendar time $t$. |

### Stationarity Transformations

| Transformation | Formula | Use |
|---|---|---|
| First difference | $\Delta Y_t=Y_t-Y_{t-1}$ | Removes trend / stabilizes mean. |
| Lag operator | $LY_t=Y_{t-1}$ | Compact notation for past values. |
| Difference operator | $\Delta Y_t=(1-L)Y_t$ | Operator form of first difference. |
| Log transform | $\log(Y_t)$ | Stabilizes variance for positive data. |
| Log difference | $\Delta \log(Y_t)=\log(Y_t)-\log(Y_{t-1})$ | Often used for returns or growth rates. |
| Seasonal difference | $\Delta_sY_t=(1-L^s)Y_t=Y_t-Y_{t-s}$ | Removes seasonal patterns. |

### Common Tests

| Test | Purpose | If $p < 0.05$ | If $p > 0.05$ |
|---|---|---|---|
| Augmented Dickey-Fuller | Unit root / non-stationarity | Stationary evidence | Unit root not rejected |
| Shapiro-Wilk | Normality | Non-normal evidence | Normality not rejected |
| Ljung-Box | Autocorrelation | Autocorrelation evidence | No autocorrelation evidence |

## 4. ACF and PACF

| Concept | Formula / definition | Use |
|---|---|---|
| Autocovariance | $\gamma_k=Cov(Y_t,Y_{t-k})$ | Dependence at lag $k$. |
| Autocorrelation | $\rho_k=\frac{\gamma_k}{\gamma_0}$ | Standardized lag dependence. |
| ACF | Autocorrelation function | Helps identify MA order and seasonality. |
| PACF | Partial autocorrelation function | Helps identify AR order. |

Model identification patterns:

| Pattern | Suggested model |
|---|---|
| ACF decays, PACF cuts off | AR($p$). |
| ACF cuts off, PACF decays | MA($q$). |
| ACF and PACF both decay | ARMA($p,q$). |
| ACF has seasonal spikes | Seasonal structure may be present. |

## 5. White Noise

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

## 6. Model Comparison

### Notation

| Symbol | Meaning |
|---|---|
| $c,\mu$ | Constant or intercept. |
| $\phi_i$ | Autoregressive coefficients. |
| $\theta_j$ | Moving-average coefficients. |
| $\varepsilon_t$ | Innovation / random error. |
| $L$ | Lag operator. |
| $d,D$ | Non-seasonal and seasonal differencing orders. |
| $P,Q$ | Seasonal AR and MA orders. |
| $s$ | Seasonal period. |
| $\beta^\top X_t$ | Exogenous regressor contribution. |
| $\omega,\alpha_i,\beta_j$ | ARCH/GARCH variance parameters. |

| Model | Main formula | Models | ACF | PACF | Notes |
|---|---|---|---|---|---|
| AR(p) | $Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t$ | Past values | Decays | Cuts at $p$ | AR(1) stationary if $|\phi|<1$. |
| MA(q) | $Y_t=\mu+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}$ | Past shocks | Cuts at $q$ | Decays | Always stationary. |
| ARMA(p,q) | AR + MA terms | Stationary mean process | Decays | Decays | Use for stationary series. |
| ARIMA(p,d,q) | $(1-L)^dY_t=ARMA(p,q)$ | Differenced series | Often slow in levels | May show unit root | Use for non-stationary series. |
| SARIMA | $ARIMA(p,d,q)\times(P,D,Q)_s$ | Seasonal ARIMA | Seasonal spikes | Seasonal spikes | Includes seasonal differencing. |
| ARIMAX | ARIMA plus $\beta^\top X_t$ | Dynamics plus regressors | Check residuals | Check residuals | Requires future exogenous values. |
| Prophet-style | $y(t)=g(t)+s(t)+h(t)+\varepsilon_t$ | Trend, seasonality, holidays | Not ACF-based | Not PACF-based | Useful for business series. |
| ARCH(q) | $\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2$ | Conditional variance | Residual squares | Residual squares | Volatility model. |
| GARCH(p,q) | $\sigma_t^2=\omega+\sum_i\alpha_i\varepsilon_{t-i}^2+\sum_j\beta_j\sigma_{t-j}^2$ | Persistent volatility | Residual squares | Residual squares | GARCH(1,1): $\alpha+\beta<1$. |
| RNN | $h_t=\tanh(W_hh_{t-1}+W_xx_t+b)$ | Sequential nonlinear patterns | N/A | N/A | Can suffer vanishing gradients. |
| LSTM | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde{c}_t$ | Longer memory | N/A | N/A | Uses gates and cell state. |
| GRU | $h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde{h}_t$ | LSTM-like with fewer parameters | N/A | N/A | No separate cell state. |

## 7. AR, MA, ARMA, and ARIMA

### AR(p)

$$
Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t
$$

| Parameter | Meaning |
|---|---|
| $p$ | Number of lagged values. |
| $\phi_i$ | Weight of each past value. |
| $\varepsilon_t$ | White-noise innovation. |

For AR(1):

$$
Y_t=c+\phi Y_{t-1}+\varepsilon_t
$$

| Value of $\phi$ | Interpretation |
|---|---|
| $|\phi|<1$ | Stationary, mean reverting. |
| $\phi\approx0$ | Low persistence. |
| $\phi\approx1$ | High persistence. |
| $\phi=1$ | Random walk, non-stationary. |
| $\phi<0$ | Alternating autocorrelation. |

For AR(1), $\rho_k=\phi^k$.

### MA(q)

$$
Y_t=\mu+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}
$$

| Parameter | Meaning |
|---|---|
| $q$ | Number of lagged shocks. |
| $\theta_j$ | Effect of past shocks. |
| $\varepsilon_t$ | Current innovation. |

For MA(1):

$$
\rho_1=\frac{\theta}{1+\theta^2}, \qquad \rho_k=0 \text{ for } k>1
$$

### ARIMA(p,d,q)

$$
ARIMA(p,d,q)=ARMA(p,q)\text{ on }(1-L)^dY_t
$$

| Parameter | Meaning |
|---|---|
| $p$ | AR order. |
| $d$ | Differencing order. |
| $q$ | MA order. |

If $d=0$, then $ARIMA(p,0,q)=ARMA(p,q)$.

## 8. SARIMA

SARIMA adds seasonal structure to ARIMA.

$$
SARIMA(p,d,q)\times(P,D,Q)_s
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
SARIMA(1,0,1)\times(0,1,1)_{12}
$$

This means AR(1), no regular differencing, MA(1), seasonal differencing 1, seasonal MA(1), and monthly annual seasonality.

## 9. Regression With Time Series Errors and ARIMAX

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

### Cointegration

Two non-stationary series are cointegrated if a linear combination of them is stationary. In regression terms, if residuals are stationary, the variables may share a long-run equilibrium.

### Multicollinearity and VIF

For exogenous variables $X_i$, the Variance Inflation Factor is:

$$
VIF_i=\frac{1}{1-R_i^2}
$$

| VIF | Interpretation |
|---|---|
| 1 | No multicollinearity. |
| 1 to 5 | Usually acceptable/moderate. |
| Above 5 or 10 | Potentially severe multicollinearity. |

## 10. Prophet-Style Decomposition

Many business forecasting tools use a decomposable model:

$$
y(t)=g(t)+s(t)+h(t)+\varepsilon_t
$$

| Component | Meaning |
|---|---|
| $g(t)$ | Trend. |
| $s(t)$ | Seasonality. |
| $h(t)$ | Holidays/events. |
| $\varepsilon_t$ | Unexplained error. |

Required columns in Prophet:

| Column | Meaning |
|---|---|
| `ds` | Date/time. |
| `y` | Observed value. |

Key outputs:

| Column | Meaning |
|---|---|
| `yhat` | Point forecast. |
| `yhat_lower` | Lower interval. |
| `yhat_upper` | Upper interval. |

## 11. ARCH and GARCH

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

ARCH(q):

$$
\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2
$$

GARCH(p,q):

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

## 12. EWMA, VaR, and Expected Shortfall

### EWMA

Exponentially Weighted Moving Average variance:

$$
\sigma_t^2=\lambda\sigma_{t-1}^2+(1-\lambda)R_{t-1}^2
$$

RiskMetrics commonly uses $\lambda=0.94$ for daily returns.

EWMA is a restricted GARCH(1,1):

$$
\omega=0,\qquad \alpha=1-\lambda,\qquad \beta=\lambda,\qquad \alpha+\beta=1
$$

### Value at Risk

VaR is a loss threshold exceeded with tail probability $\alpha$:

$$
P(L>VaR_\alpha)=\alpha
$$

Equivalently:

$$
P(L\leq VaR_\alpha)=1-\alpha
$$

For a 95 percent VaR, $\alpha=0.05$.

Delta-normal form:

$$
VaR_t^\alpha=\mu_t+z_\alpha\sigma_t
$$

### Backtesting VaR

Define an exception indicator:

$$
I_t=
\begin{cases}
1, & \text{if actual loss exceeds VaR} \\
0, & \text{otherwise}
\end{cases}
$$

Total exceptions:

$$
N=\sum_{t=1}^{T}I_t
$$

Expected exceptions:

$$
E(N)=T\alpha
$$

Under correct calibration:

$$
N\sim Binomial(T,\alpha)
$$

### Expected Shortfall

Expected Shortfall, also called Conditional VaR or CVaR, measures the average loss beyond VaR:

$$
ES_\alpha=E[L\mid L>VaR_\alpha]
$$

VaR gives a threshold. Expected Shortfall gives the average severity past that threshold.

## 13. Neural Sequence Models

| Model | Core idea | Strength | Weakness |
|---|---|---|---|
| RNN | Recurrent hidden state | Simple sequence baseline | Vanishing gradients. |
| LSTM | Hidden state plus memory cell and gates | Longer dependencies | More parameters. |
| GRU | Gated recurrent unit without separate cell | Efficient memory model | Less expressive in some tasks. |

Typical supervised forecasting setup:

1. Choose a window length $L$.
2. Use $(y_{t-L},\ldots,y_{t-1})$ as input.
3. Predict $y_t$ or multiple future steps.
4. Split train/test by time, never by random shuffle across time.
5. Scale using training data only.

## 14. Forecast Evaluation Metrics

Let $e_t=y_t-\hat{y}_t$.

| Metric | Formula | Interpretation |
|---|---|---|
| ME | $ME=\frac{1}{n}\sum_{t=1}^{n}e_t$ | Mean bias. |
| MAE | $MAE=\frac{1}{n}\sum_{t=1}^{n}|e_t|$ | Average absolute error. |
| MSE | $MSE=\frac{1}{n}\sum_{t=1}^{n}e_t^2$ | Penalizes large errors. |
| RMSE | $RMSE=\sqrt{\frac{1}{n}\sum_{t=1}^{n}e_t^2}$ | Error in original units. |
| MAPE | $MAPE=\frac{100}{n}\sum_{t=1}^{n}\left|\frac{e_t}{y_t}\right|$ | Percentage error; unstable near zero. |

## 15. Model Selection Quick Guide

| Question | Direction |
|---|---|
| Is the series stationary? | Consider AR, MA, or ARMA. |
| Is there trend / unit root? | Difference and consider ARIMA. |
| Is there fixed seasonality? | Consider SARIMA or seasonal regressors. |
| Are external predictors known in the future? | Consider ARIMAX/SARIMAX with exogenous variables. |
| Are holidays/events important? | Consider Prophet-style decomposition or regressors. |
| Are residuals squared autocorrelated? | Consider ARCH/GARCH. |
| Are nonlinear long dependencies important and data is large enough? | Consider LSTM/GRU models. |

## 16. Exam-Style Rules

| Question | Answer |
|---|---|
| What does AR use? | Past values of the series. |
| What does MA use? | Past forecast errors/shocks. |
| What does ARMA combine? | AR and MA. |
| What does ARIMA add? | Differencing. |
| When is ARIMA equal to ARMA? | When $d=0$. |
| What does SARIMA add? | Seasonal structure. |
| What does $s$ mean? | Seasonal period. |
| What does $D$ do? | Seasonal differencing. |
| What is ARIMAX? | ARIMA with exogenous variables. |
| What does ARCH model? | Conditional variance using squared past errors. |
| What does GARCH add? | Past conditional variances. |
| What is volatility clustering? | Large moves follow large moves; small moves follow small moves. |
| What is GARCH usually used to predict? | Volatility / risk, not direction. |
| Does zero correlation imply independence? | No, except in special cases such as jointly Gaussian variables. |
| Correct white-noise implication chain? | $GWN\Rightarrow SWN\Rightarrow WN$. |

