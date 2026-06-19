# 12. Evaluation and Model Selection

## Forecast Evaluation Metrics

Let $e_t=y_t-\hat{y}_t$.

| Metric | Formula | Interpretation |
|---|---|---|
| ME | $ME=\frac{1}{n}\sum_{t=1}^{n}e_t$ | Mean bias. |
| MAE | $MAE=\frac{1}{n}\sum_{t=1}^{n}\lvert e_t\rvert$ | Average absolute error. |
| MSE | $MSE=\frac{1}{n}\sum_{t=1}^{n}e_t^2$ | Penalizes large errors. |
| RMSE | $RMSE=\sqrt{\frac{1}{n}\sum_{t=1}^{n}e_t^2}$ | Error in original units. |
| MAPE | $MAPE=\frac{100}{n}\sum_{t=1}^{n}\left\lvert\frac{e_t}{y_t}\right\rvert$ | Percentage error; unstable near zero. |
| sMAPE | $sMAPE=\frac{100}{n}\sum_{t=1}^{n}\frac{2\lvert e_t\rvert}{\lvert y_t\rvert+\lvert\hat{y}_t\rvert}$ | Symmetric percentage-style error. |
| MASE | $MASE=\frac{MAE}{\frac{1}{n-m}\sum_{t=m+1}^{n}\lvert y_t-y_{t-m}\rvert}$ | Scales error by a seasonal naive baseline. |

## Model Selection Quick Guide

| Question | Direction |
|---|---|
| Is the series stationary? | Consider AR, MA, or ARMA. |
| Is there trend / unit root? | Difference and consider ARIMA. |
| Is there fixed seasonality? | Consider SARIMA or seasonal regressors. |
| Are external predictors known in the future? | Consider ARIMAX/SARIMAX with exogenous variables. |
| Are holidays/events important? | Consider Prophet-style decomposition or regressors. |
| Are residuals squared autocorrelated? | Consider ARCH/GARCH. |
| Are nonlinear long dependencies important and data is large enough? | Consider LSTM/GRU models. |

## Validation Rules

| Rule | Reason |
|---|---|
| Split by time | Random splits leak future information. |
| Use rolling-origin evaluation | Measures performance across multiple forecast origins. |
| Compare to naive baselines | Complex models should beat simple seasonal or random-walk forecasts. |
| Inspect residuals | Good forecasts leave residuals with little structure. |
