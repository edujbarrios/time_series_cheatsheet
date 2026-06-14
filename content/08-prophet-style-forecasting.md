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

