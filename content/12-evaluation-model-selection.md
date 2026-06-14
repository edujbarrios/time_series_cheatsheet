# 12. Evaluation and Model Selection

## Forecast Evaluation Metrics

Let $e_t=y_t-\hat{y}_t$.

| Metric | Formula | Interpretation |
|---|---|---|
| ME | $ME=\frac{1}{n}\sum_{t=1}^{n}e_t$ | Mean bias. |
| MAE | $MAE=\frac{1}{n}\sum_{t=1}^{n}|e_t|$ | Average absolute error. |
| MSE | $MSE=\frac{1}{n}\sum_{t=1}^{n}e_t^2$ | Penalizes large errors. |
| RMSE | $RMSE=\sqrt{\frac{1}{n}\sum_{t=1}^{n}e_t^2}$ | Error in original units. |
| MAPE | $MAPE=\frac{100}{n}\sum_{t=1}^{n}\left|\frac{e_t}{y_t}\right|$ | Percentage error; unstable near zero. |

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

