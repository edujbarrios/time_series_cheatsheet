# 02. Components and Stationarity

## Components

| Component | Meaning | Key idea |
|---|---|---|
| Trend | Long-run movement. | Can rise, fall, or remain stable. |
| Cycle | Fluctuations without fixed period. | Often linked to business or structural cycles. |
| Seasonality | Repeating pattern with fixed period. | Daily, weekly, monthly, yearly, etc. |
| Noise | Irregular unexplained variation. | No clear deterministic pattern. |

## Weak Stationarity

A weakly stationary process has stable first and second moments over time.

| Property | Formula | Meaning |
|---|---|---|
| Constant mean | $E(Y_t)=\mu$ | Mean does not depend on $t$. |
| Constant variance | $Var(Y_t)=\sigma^2<\infty$ | Spread does not change over time. |
| Stable autocovariance | $Cov(Y_t,Y_{t-k})=\gamma_k$ | Depends on lag $k$, not calendar time $t$. |

## Transformations

| Transformation | Formula | Use |
|---|---|---|
| First difference | $\Delta Y_t=Y_t-Y_{t-1}$ | Removes trend / stabilizes mean. |
| Lag operator | $LY_t=Y_{t-1}$ | Compact notation for past values. |
| Difference operator | $\Delta Y_t=(1-L)Y_t$ | Operator form of first difference. |
| Log transform | $\log(Y_t)$ | Stabilizes variance for positive data. |
| Log difference | $\Delta \log(Y_t)=\log(Y_t)-\log(Y_{t-1})$ | Often used for returns or growth rates. |
| Seasonal difference | $\Delta_sY_t=(1-L^s)Y_t=Y_t-Y_{t-s}$ | Removes seasonal patterns. |

## Common Tests

| Test | Purpose | If $p < 0.05$ | If $p > 0.05$ |
|---|---|---|---|
| Augmented Dickey-Fuller | Unit root / non-stationarity | Stationary evidence | Unit root not rejected |
| Shapiro-Wilk | Normality | Non-normal evidence | Normality not rejected |
| Ljung-Box | Autocorrelation | Autocorrelation evidence | No autocorrelation evidence |

