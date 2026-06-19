# 08. Prophet-Style Forecasting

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

## Required Columns

| Column | Meaning |
|---|---|
| `ds` | Date/time. |
| `y` | Observed value. |

## Key Outputs

| Column | Meaning |
|---|---|
| `yhat` | Point forecast. |
| `yhat_lower` | Lower interval. |
| `yhat_upper` | Upper interval. |

## Practical Notes

| Feature | Use |
|---|---|
| Changepoints | Capture trend changes. |
| Holidays | Add event effects. |
| Additive seasonality | Seasonal amplitude is stable. |
| Multiplicative seasonality | Seasonal amplitude grows with the level. |

## When It Works Well

| Situation | Why it helps |
|---|---|
| Multiple seasonalities | Fourier terms can represent smooth repeating patterns. |
| Known events | Holiday/event regressors can isolate calendar effects. |
| Trend breaks | Changepoints allow piecewise trend changes. |
| Strong autocorrelated residuals | Add ARIMA-style residual modeling or compare against SARIMA. |
